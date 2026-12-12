---
HasBanner: false
draft: false
releaseDate: '2023-03-04'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.30
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.30{#changelog330 }
![image1](images/projects/af9e5405a8329d7de8959238a3d499da780c1598.png)

Datum objavljivanja: 2023-03-04

Izdanje 3.30 „s-Hertogenbosch” inovativnog projekta QGIS donosi širok raspon promena i optimizacija njegove programerske zajednice.

Početni ekran prikazuje deo opštinske karte „Gemeentekaart” grada s-Hertogenbosch iz 1867. Pripada seriji od 1200 karata svih tadašnjih holandskih opština, objavljenih u atlasima za svaku od 11 oblasti. Sve su istog formata, osim velikih opština, za koje je korišćen dvostruki format prilagođen stranici. Serija je međunarodno nagrađena za tačnost i potpunost. Autor je Jacob Kuyper (1821–1908), najpoznatiji holandski geograf i kartograf svog doba. Tekst i sliku početne karte obezbedio je [atlasandmap.com](https://atlasandmap.com)

Ugrađena integracija sa GeoNode-om preneta je u spoljni dodatak, koristeći snažna proširenja QGIS API-ja dodataka iz novijih izdanja.

Korisnike očekuju nove funkcije i bolji rad: tabele atributa rastera, pametno i podesivo sortiranje pri učitavanju slojeva, bolje GPS alatke, dinamičniji vidžeti obrazaca, ugrađeni pregledi multimedijalnih priloga, bolja integracija sa servisima u oblaku, proširenja standarda metapodataka i brojna druga unapređenja.

Kratak pregled svih novih funkcionalnosti dostupan je u video-prikazu na YouTube-u: <https://www.youtube.com/watch?v=q7O819lFKc4>

<div style="position:relative;width:100%;height:0;padding-bottom:56.25%"><iframe style="position:absolute;top:0;left:0;width:100%;height:100%" src="https://www.youtube.com/embed/q7O819lFKc4" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope;" allowfullscreen></iframe></div>

QGIS je zajednički poduhvat i želimo da izrazimo veliku zahvalnost programerima, autorima dokumentacije, testerima i mnogim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da bi ova izdanja bila moguća. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili na drugi način doprinesete da QGIS bude još bolji, posetite [QGIS.ORG](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i članovi pokrovitelji. Aktuelni spisak donatora sa većim i manjim novčanim prilozima nalazi se na [listi donatora](https://qgis.org/en/site/about/sustaining_members.html#list-of-donors). Za zvanično članstvo pokrovitelja pogledajte [stranicu članstva](https://qgis.org/en/site/about/sustaining_members.html). Sponzorisanje finansira redovne sastanke programera, održavanje infrastrukture i ispravke grešaka. Potpun spisak sadašnjih sponzora nalazi se u nastavku — veliko hvala svima!

{{<fund type="active" >}}

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Promene koje narušavaju kompatibilnost
### Mogućnost: Ukidanje kompatibilnosti simbolike projekta sa QGIS-om 3.16 i starijim
Prethodne verzije QGIS-a upisivale su mnogo objekata kompatibilnosti u XML strukturu projekata da bi se simbolika mogla otvoriti u QGIS-u 3.16 i starijim verzijama. Ta kompatibilnost uklonjena je iz budućih izdanja.

Ovu mogućnost je razvio [Denis Rouzaud](https://github.com/3nids)
## Алати карте
### Mogućnost: Oblačići karte za rastere
Ranije su oblačići karte bili dostupni samo za vektorske slojeve, ali promene API-ja omogućile su njihovu primenu i na druge tipove.

Rasterski slojevi sada podržavaju oblačiće karte, a njihove mogućnosti proširuju nove funkcije izraza:
- `map_to_html_table`: pretvara mapu, strukturu parova ključ–vrednost, u HTML tabelu
- `map_to_html_dl`: pretvara mapu, strukturu parova ključ–vrednost, u HTML listu definicija
- `raster_attributes`: izrađuje mapu sa nazivima polja kao ključevima i vrednostima tabele atributa rastera iz zapisa koji odgovara zadatoj rasterskoj vrednosti
- novi opseg izraza „Položaj sloja karte” definiše promenljivu `@layer_cursor_point` sa koordinatama sloja ispod pokazivača, u CRS-u sloja

![image3](images/entries/7cc33f0191d7461c103eef9eb792495d4b298dd6.webp)

Razvoj ove mogućnosti finansirao je NOAA OCS Hydrography

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Identifikacija pomeranjem miša, bez klika
Nova opcija omogućava pokretanje alatke za identifikaciju pomeranjem miša, bez klika na prikaz.

Ponaša se skoro isto kao podrazumevana identifikacija, ali korisnik ne mora da klikne ili pritisne prečicu. Radi slično oblačićima karte, uz prednosti identifikacije poput podrške za više tipova slojeva i izvedene informacije.

Podrazumevani tajmer pokreće identifikaciju posle 300 milisekundi, radi izbegavanja problema sa performansama pri pomeranju miša.

![image4](images/entries/36bfbae2b85c46b304ea84c05ce819fd69a66d38.gif)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Korisnički interfejs
### Mogućnost: Funkcije tabele atributa zasnovane na ograničenjima
U tabeli atributa dostupni su novo uslovno stilizovanje i filteri objekata prema neuspelim ograničenjima.

Mogu se prikazati ili sakriti objekti koji krše stroga ili blaga ograničenja. Novi tip uslovnog stila, uz postojeće stilove redova i polja, ističe objekte koji ne ispunjavaju ograničenja sloja.

![image5](images/entries/4ad89600c1e78bca863927f30581319b86afe6f1.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Dodatna polja GPS informacionog panela i trake alatki
GPS informacioni panel sada sadrži ukupnu dužinu traga i rastojanje od njegovog početka. Ove vrednosti mogu se opciono prikazati i u informacionoj oznaci GPS trake alatki, ali ta opcija nije podrazumevano uključena.

Među dostupnim GPS vrednostima panela sada je i elipsoidna visina.

Razvoj ove mogućnosti finansirao je NIWA

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Preuređen GPS informacioni panel i unapređeno korišćenje
GPS informacioni panel temeljno je prerađen radi jednostavnijeg i ujednačenijeg korišćenja GPS-a u QGIS-u.

Ranije su **sve** GPS funkcije aplikacije bile u jednom informacionom panelu: podešavanje veze, digitalizacija i prikaz podataka. Interfejs je postao pretrpan i težak za korišćenje.

GPS funkcije sada su podeljene:
1. Retko menjana podešavanja na nivou aplikacije nalaze se na GPS kartici opcija QGIS podešavanja.
2. Nova plutajuća GPS traka alatki sadrži najčešće korišćene operacije.
3. Poslednja radnja trake otvara GPS podešavanja sa opcijama koje se obično menjaju tokom sesije i zato treba da budu lako dostupne.
4. GPS informacioni vidžet sada prikazuje samo **informacije**: ostale su kartice informacija i signala. I dalje sadrži prečicu za povezivanje i prekid veze i dugme podešavanja sa istim menijem kao GPS traka.

Klasa informacionog vidžeta sada je odgovorna ISKLJUČIVO za prikaz GPS podataka, a nove namenske klase obrađuju digitalizaciju iz GPS-a, novu traku alatki i podešavanja.

![image6](images/entries/206ae34a728a37cae967f60887b5a7f2bbd94c0f.webp)

Razvoj ove mogućnosti finansirao je NIWA

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Симбологија
### Mogućnost: Unapređene opcije SLD izvoza
Novo proširenje API-ja za izvoz Styled Layer Descriptor-a (SLD) postoji paralelno sa starim opcijama i pruža dodatne mogućnosti precizne kontrole izvoza.

Uključuje izvoz složenih stilova poligonskih slojeva kao spoljnih grafičkih simbola, sačuvanih uz izvezeni SLD.

![image7](images/entries/cce332a4adc8cc7a24ead53acd8924431f1085f2.webp)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Приказивање
### Mogućnost: Globalno senčenje terena karte
Korisnici sada mogu primeniti globalno senčenje terena zasnovano na visinama *svih* aktivnih slojeva sa visinskom podrškom, uključujući:
- Rasterske slojeve, ako je u svojstvima uključeno predstavljanje visinske površi
- Mrežne slojeve
- Slojeve oblaka tačaka.

Visine na određenom položaju kombinuju se iz svih odgovarajućih slojeva, a bira se jedna od dve metode:
- Uzima se najveća visina
- Uzima se visina najvišeg sloja u stablu slojeva

Trenutno su realizovani efekti osvetljenja očne kupole i senčenog reljefa.

Podešavanja senčenja visina dostupna su:
- U svojstvima projekta, na kartici visinskih podešavanja
- Na novoj kartici globalnog senčenja terena u panelu stilizovanja sloja

![image8](images/entries/e75c69fb42f1916ceaf4b30f589154dc47881c6f.webp)

Razvoj ove mogućnosti finansirale su [inicijative grupnog finansiranja QGIS zajednice](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Ovu mogućnost je razvio [Vincent Cloarec](https://github.com/vcloarec)
### Mogućnost: Podrška za eksponente i indekse u iscrtavaču teksta
Tekstualne stavke QGIS-a sada podržavaju eksponente i indekse.

To omogućava:
- Komponente `<sup>superscript</sup>` / `<sub>subscript</sub>` u tekstu, sa odgovarajućim vertikalnim poravnanjem i automatskom veličinom od dve trećine osnovnog fonta. Fiksna veličina može se zadati CSS pravilima u HTML-u, npr. `<sup style="font-size:33pt">super</sup>`
- CSS pravila `vertical-align: super` ili `vertical-align: sub` u drugim HTML elementima

![image9](images/entries/24e510e32b919b373d09e5fe8536cfc0dfd0d66e.webp)

Razvoj ove mogućnosti finansirao je OSGEO UK

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## 3D mogućnosti
### Mogućnost: Ograničavanje 2D obuhvata 3D scene
Iscrtani obuhvat 3D scene sada se može ograničiti na objekte koji presecaju zadati 2D obuhvat.

Način ograničavanja zavisi od tipa izvornog sloja:
- Ravan teren, DEM i mrežni teren *isecaju se* na zadati obuhvat
- Oblaci tačaka *učitavaju samo tačke unutar* obuhvata
- Vektorski slojevi *učitavaju samo objekte koji presecaju* obuhvat

Filtriranje mrežnih slojeva prema obuhvatu još se razvija.

![image10](images/entries/a8135c9cfcaa91fdc540512f36cf276a2cdb4f02.webp)

Razvoj ove mogućnosti finansirale su [inicijative grupnog finansiranja QGIS zajednice](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Ovu mogućnost je razvio [Stefanos Natsis](https://github.com/uclaros)
### Mogućnost: Bolja kontrola kamere
Nekoliko unapređenja olakšava rad:
- Puni zum uzima u obzir raspon visina, pa korisnik više ne bi trebalo da završi iza scene
- Vertikalno pomeranje kamere pomoću Ctrl + Shift + levog tastera miša
- Zumiranje točkićem tokom pomeranja miša
- Nastavljanje zumiranja desnim tasterom kada pokazivač izađe iz prikaza

Razvoj ove mogućnosti finansirale su [inicijative grupnog finansiranja QGIS zajednice](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Rasporedi za štampu
### Mogućnost: Upravljač prečicama u rasporedima za štampu
Upravljač prečicama iz menija podešavanja glavnog QGIS interfejsa omogućava podešavanje i zamenu postojećih prečica i korisničkih načina izvršavanja QGIS radnji.

Sličan dijalog sada je dodat rasporedima za štampu radi produktivnijeg rada.

![image11](images/entries/ce065abd5dfe0a678e461a12e0efef92c5acaae3.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Iscrtavač teksta u legendama rasporeda
Ova promena omogućava sve mogućnosti iscrtavača teksta za naslove, podnaslove i tekst stavki legende.

Mogu se podešavati baferi, senke, razmak fonta i druge opcije tekstualnih formata, uključujući mešano HTML oblikovanje.

Razvoj ove mogućnosti finansirao je NIBIO

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Izrazi
### Mogućnost: Funkcija feature_id()
Nova funkcija izraza `feature_id($feature)` omogućava dobijanje ID-a objekta.

Prihvata jedan argument koji mora biti objekat. Zato se može koristiti sa rezultatom funkcija koje vraćaju objekte, poput „get_feature” i „overlay\_\*”.

![image12](images/entries/6536913b10d68dded9a54bc58ba003b821b100f6.webp)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Nove funkcije is_feature_valid() i is_attribute_valid()
Nove funkcije izraza `is_feature_valid()` i `is_attribute_valid()` proveravaju objekat ili atribut prema ograničenjima polja zadatog vektorskog sloja. Izbor izrazom tako može pronaći objekte sa neispunjenim ograničenjima. Iscrtavač zasnovan na pravilima može ih i vizuelno označiti simbolikom prema ispravnosti ograničenja.

![image13](images/entries/f6a73012edcc84033d40e91bc6216365fd4f5ae6.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Funkcije izraza x_at, y_at, z_at i m_at
Postojeće \$functions smatraju se zastarelim (\$x_at`and`\$y_at\`), a umesto rada samo sa tekućom geometrijom nove funkcije prihvataju geometriju objekta kao argument.

Promene uključuju i slične funkcije za druge mere geometrije:
- x_at(geometry, i)
- y_at(geometry, i)
- z_at(geometry, i)
- m_at(geometry, i)

Razvoj ove mogućnosti finansirala je [Métropole Européenne de Lille](https://www.lillemetropole.fr/)

Ovu mogućnost je razvio [Antoine Facchini](https://github.com/Koyaani)
## Upravljanje podacima
### Mogućnost: Razdvajanje formata prikaza i vrednosti pri uređivanju DateTime polja
Unapređeno upravljanje datumom i vremenom izričito definiše lokalizovano oblikovanje *prikaza*, dok unos, uređivanje i čuvanje vrednosti ostaju usklađeni sa međunarodnim vremenskim standardima.

Razvoj ove mogućnosti finansirao je [3liz](https://3liz.com)

Ovu mogućnost je razvio [rldhont](https://github.com/rldhont)
### Mogućnost: Direktno beleženje GPS tačaka i tragova u GeoPackage ili Spatialite bazu
Kada se uključi u podešavanjima GPS trake, radnja beleženja u GeoPackage/Spatialite traži izbor postojeće GPKG ili SpatiaLite datoteke ili unos novog naziva. U njoj se prave tabele „gps_points” i „gps_tracks” sa unapred definisanom strukturom.

Sve dolazne GPS poruke beleže se u sloj gps_points, zajedno sa brzinom, azimutom, visinom i tačnošću GPS-a.

Pri prekidu GPS veze ili zatvaranju QGIS-a ceo zabeleženi trag dodaje se tabeli gps_tracks, uz izračunate podatke poput dužine i vremena početka i završetka.

Razvoj ove mogućnosti finansirao je NIWA

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izričita opcija pomeraja od UTC-a za GPS vremenske oznake
Korisnik može ručno uneti željeni pomeraj od UTC-a za čuvanje GPS vremenskih oznaka, radi letnjeg računanja vremena ili složenijih vremenskih zona.

Razvoj ove mogućnosti finansirao je NIWA

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Podrška za tabele atributa rastera (RAT)
QGIS sada ima opsežnu podršku za tabele atributa rastera (RAT).

Dodat je novi RAT interfejs QGIS API-ja. Podržane su tabele kojima upravljaju dobavljači rastera (GDAL), kao i opšte tabele atributa vrednosti (VAT) u pratećim DBF datotekama.

Veliki deo funkcija [Python RAT dodatka](https://github.com/noaa-ocs-hydrography/qgis-raster-attribute-table-plugin) prenet je u QGIS radi ugrađene podrške. Nove radnje grafičkog interfejsa omogućavaju:
- **Automatsko stilizovanje rastera**: ako RAT pri dodavanju rastera sadrži stilove, QGIS ih podrazumevano primenjuje. Radi za ugrađene RAT tabele i prateće VAT.DBF datoteke sa istim osnovnim nazivom kao raster.
- **RAT reklasifikacija**: raster se reklasifikuje izborom druge kolone
- **RAT identifikacija**: alatka za identifikaciju prikazuje vrednosti reda koji odgovara vrednosti piksela
- **RAT svojstva**: nova kartica tabele atributa dostupna je u svojstvima rasterskog sloja
- **RAT uređivanje**: osnovne mogućnosti uređivanja tabela
- **RAT izrada iz tekuće klasifikacije**: izrada iz postojećih paletnih ili jednokanalnih pseudokolor stilova

Galerija ovih funkcija u radu [dostupna je na GitHub-u](https://github.com/qgis/QGIS/pull/50687)

![image14](images/entries/4406611cee132d2bfae92d9ba01681464f333928.gif)

Razvoj ove mogućnosti finansirao je NOAA OCS Hydrography

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
## Metapodaci i MetaSearch
### Mogućnost: Ključni datumi u metapodacima sloja i projekta
Standardu QGIS metapodataka sloja i projekta dodata su polja:
- Datum izrade
- Datum objavljivanja
- Datum revizije
- Datum zamene

Ranije metapodaci sloja nisu imali datume, dok su metapodaci projekta sadržali samo datum izrade

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Obrasci i vidžeti
### Mogućnost: Audio-vizuelni multimedijalni prilozi atributa
Vidžet spoljnog resursa dobio je multimedijalnu podršku za reprodukciju zvučnih i video-datoteka u pregledniku priloga.

Dodata su podešavanja spoljnih resursa sa dve nove stavke izbora ugrađenog preglednika. Video prikaz poštuje zadatu visinu; ako je automatska, širi se do dostupnog prostora.

Ovo uključuje razvoj objekta `QgsMediaWidget` u QGIS API-ju radi proširene multimedijalne podrške.

![image15](images/entries/75fcba5750d9ce4bb1b7ad41089dd39fd11ae827.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Mogućnost uređivanja vidžeta obrasca definisana podacima
Stanje polja „Može se uređivati” sada se kontroliše izrazom sa kontekstom obrasca. Može se koristiti `current_value( '<field_name>' )` za dinamičku promenu prema drugim poljima obrasca.

![image16](images/entries/ce2bc7938c4c5f28d3f0d872e9045c856ef79ef1.gif)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://geo.so.ch/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Vidžet razmaka za obrasce atributa sa prevlačenjem
Novi vidžet razmaka opciono crta horizontalnu liniju, pružajući veću kontrolu prikaza obrazaca, tematsko razdvajanje i bolje poravnanje.

Prikazuje se kao prazan prostor koji ručno razdvaja ostale objekte obrasca.

Kada se uključi crtanje linije, prostor se popunjava linijom nalik horizontalnom razdelniku, odnosno HTML oznaci `<hr>`.

![image17](images/entries/72c262227fb339abd30833edc712ead25d943044.webp)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://geo.so.ch/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Dinamički tekstualni vidžeti sa current_value podrškom
Tekstualni vidžeti sada se dinamički podešavaju prema vrednostima polja tekućeg obrasca pomoću funkcije `current_value()` koja se izračunava u objektu `QLabel`.

Izraz `current_value( '<field_name>' )` izračunava se i ažurira obrazac pri promeni vrednosti polja.

![image18](images/entries/6de3cc5d5a6d002fd014717e57f251ec9b0147d9.gif)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://geo.so.ch/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Dinamički HTML vidžeti sa current_value podrškom
HTML vidžeti sada podržavaju dinamičko podešavanje prema vrednostima polja tekućeg obrasca pomoću funkcije `current_value`.

Izraz `current_value( '<field_name>' )` izračunava se i ažurira obrazac pri promeni vrednosti polja.

![image19](images/entries/f04157ac77cf00862595f8b75707c8126e121ce4.gif)

Razvoj ove mogućnosti finansirao je [Kanton Solothurn](https://geo.so.ch/)

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Višestruki izbor sa filtriranjem u vidžetu veze vrednosti
Vidžet veze vrednosti ranije je zanemarivao automatsko dopunjavanje kada je dozvoljen višestruki izbor. Sada obe opcije rade zajedno, uz polje za pretragu na vrhu tabele koje filtrira vrednosti. Bez dopunjavanja polje se, kao ranije, ne prikazuje.

![image20](images/entries/3ec355e558ca705d17be8f21c79c613d1022630a.gif)

Razvoj ove mogućnosti finansirao je [QGIS Norway](http://www.qgis.no/)

Ovu mogućnost je razvio [Stefanos Natsis (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Легенда слоја
### Mogućnost: Unapređeno određivanje redosleda novih slojeva
Dostupne su podesive metode umetanja u stablo slojeva i automatsko sortiranje slojeva dodatih prevlačenjem.

Ranije su novi slojevi uvek učitavani iznad aktivnog sloja.

Nove opcije pružaju veću kontrolu dodavanja slojeva:
- Uvek na vrh stabla slojeva
- Optimalni indeks/položaj u grupi trenutno aktivnog sloja

Optimalni indeks pametno raspoređuje slojeve prema tipu, na primer tačke iznad površina, znatno olakšavajući rad početnicima.

Slojevi dodati prevlačenjem umeću se na mesto pokazivača pri otpuštanju, radi predvidivog i intuitivnog iscrtavanja.

![image21](images/entries/a2f44bdf5df6e8b33dc71c975cbb9c01cfa4845c.webp)

Razvoj ove mogućnosti finansirala je [švajcarska QGIS korisnička grupa](https://www.qgis.ch/)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Обрада
### Mogućnost: Dodatne opcije XYZ izvoza pločica za Leaflet HTML izlaz
Algoritam generisanja XYZ pločica dobio je tri nova opciona napredna parametra:
- Наслов Leaflet HTML излаза
- Приписивање ауторства у Leaflet HTML излазу
- Укључи OpenStreetMap основну карту у Leaflet HTML излаз

![image22](images/entries/a96f4972c9664c8887220b0a218103c053050e71.webp)

Ovu mogućnost je razvio [Björn Hinkeldey](https://github.com/pathmapper)
### Mogućnost: Vrednosti parametara definisane podacima u qgis_process
Mnogi algoritmi podržavali su parametre definisane podacima, ali oni nisu mogli da se zadaju kroz qgis_process niti da se predstave u JSON-u i njegovim komandama. To je ograničavalo QGIS obradu iz komandne linije.

Nova sintaksa omogućava takve parametre u qgis_process operacijama, a kopiranje podešavanja algoritma iz QGIS-a sada ih ispravno obrađuje.

Argumenti komandne linije zadaju se prefiksom `expression:` unutar tekstualnog niza, a JSON definicija objektom izraza tipa `data_defined`. Posebne znakove treba zaštititi prema kontekstu upotrebe.

Za izraz `@variable*"field_name"*to_int('2')/100`, sintaksa komandne linije je:

    --PARAMETER='expression:@variable*"field_name"*to_int('\''2'\'')/100'
    
A JSON predstava je:

    "inputs": {
      "PARAMETER": {
        "expression": "@variable*\"field_name\"*to_int('2')/100",
        "type": "data_defined"
      },
      "OUTPUT": "TEMPORARY_OUTPUT"
    }
    
Razvoj ove mogućnosti finansirao je flamanski Istraživački institut za prirodu i šume

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Nova funkcija load_layer
Nova funkcija izraza `load_layer`, zasad dostupna samo u izrazima obrade, učitava sloj prema tekstu izvora i nazivu dobavljača.

Namenjena je funkcijama izraza koje direktno upućuju na slojeve, poput agregatnih funkcija, uz unapred zadatu putanju sloja.

Tako se ove funkcije mogu koristiti van projekta, na primer kroz qgis_process, za složene agregatne proračune u algoritmu preuređivanja polja, bez pravljenja privremenog projekta.

Razvoj ove mogućnosti finansirao je flamanski Istraživački institut za prirodu i šume

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Interfejs za definisanje obuhvata u GDAL rasterskom kalkulatoru
GDAL rasterski kalkulator sada ima interfejs za korisnički obuhvat, pa više nije potrebno zadavati `--extent` u naprednim opcijama.

Ovu mogućnost je razvio [Nicolas Godet](https://github.com/nicogodet)
## Opcije aplikacije i projekta
### Mogućnost: Čuvanje izabrane GPS komponente u M vrednostima geometrije
Novo podešavanje GPS panela omogućava izradu geometrija sa M vrednostima kroz ugrađene alatke za GPS beleženje. Važi i za objekte digitalizovane iz GPS zapisa i za novo beleženje u GeoPackage/SpatiaLite.

Kao m vrednosti mogu se sačuvati vremenske oznake u milisekundama od epohe, brzina po tlu, visina, azimut i komponente tačnosti.

Razvoj ove mogućnosti finansirao je NIWA

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Izričit izbor odredišnog sloja GPS traga, sačuvan u projektu
Ranije je odredišni sloj novih GPS objekata pratio trenutno izabrani sloj. To je otežavalo pripremu projekata za GPS digitalizaciju, jer su pri drugim radnjama korisnika novi objekti nepredvidivo odlazili u različite slojeve.

Odredišni GPS sloj sada korisnik izričito bira. Posle izbora može raditi sa ostalim slojevima, uz sigurnost da nove GPS radnje upisuju objekte u pravi sloj. Izbor se čuva u projektu i automatski vraća pri otvaranju. To olakšava pripremu terenskih projekata za druge korisnike, ručno ili skriptama.

Dodatna unapređenja obuhvataju:
- Odredišni GPS sloj automatski prelazi u režim uređivanja pri izradi objekta, uz obaveštenje korisniku. Time se prati pristup interaktivnih alatki za oznake i izbegava ranije neobjašnjeno nečuvanje objekata.
- Radnje GPS trake pametnije prate stanje projekta, GPS-a i tekućeg traga, pa su omogućene samo kada imaju smisla
- Unapređen interfejs i oblačići pomoći

![image23](images/entries/9563911d7eeb4412cd32f237969579aa1ed6aa90.gif)

Razvoj ove mogućnosti finansirao je NIWA

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Grafikoni profila
### Mogućnost: Stavka prikaza visinskog profila za QGIS Quick
Nova stavka visinskog profila za [QGIS Quick](https://api.qgis.org/api/qgsquick.html) omogućava korišćenje ovih alatki u drugim višeplatformskim i mobilnim QGIS aplikacijama.

![image24](images/entries/f870a9112a3577742c6f8c6a98b142b23145d525.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Grafikoni visinskog profila u rasporedima za štampu
Grafikoni profila sada se mogu uključiti u rasporede za štampu! Novo dugme „Dodaj visinski profil” pravi prazan grafikon. Dugmetom „Kopiraj iz profila” u svojstvima stavke preuzima se aktivni visinski profil glavnog QGIS prozora.

Visinski profil ima bogata podešavanja:
- slojevi koji se uključuju
- tolerancija krive profila
- rasponi grafikona: najmanje i najveće rastojanje i visina
- granice i boje područja grafikona
- svojstva osa rastojanja i visine: razmaci oznaka, izgled mreže, fontovi i drugo

![image25](images/entries/ca6f01c1c76d7cff23ff8d27492734c74b8c3973.webp)

Razvoj ove mogućnosti finansirale su [inicijative grupnog finansiranja QGIS zajednice](https://www.lutraconsulting.co.uk/crowdfunding/pointcloud-processing-qgis)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Претраживач
### Mogućnost: Izrada i uređivanje relacija skupova podataka u pregledaču
Mogu se praviti ugrađene definicije relacija u ESRI FileGeodatabase, GeoPackage i SQLite bazama.

Podržani su brisanje i izmena postojećih relacija, u granicama mogućnosti konkretnog formata baze.

![image26](images/entries/2e902df01faff7f71bdfe3854c5b1a38e013e8d8.gif)

Razvoj ove mogućnosti finansirala je Provincie Zuid-Holland

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
## Dobavljači podataka
### Mogućnost: Uklanjanje ugrađenog GeoNode dobavljača
Ugrađeni GeoNode dobavljač uklonjen je iz QGIS-a i sada je dostupan kao [dodatak](https://geonode.org/QGISGeoNodePlugin/).

Promenu su omogućila proširenja API-ja dodataka za potrebne funkcije, poput upravljača izvorima podataka, a sprovedena je prema [QEP-u 262](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/262).

Ovu mogućnost je razvio [Giovanni Allegri](https://github.com/giohappy)
### Mogućnost: Direktno dodavanje XYZ sloja pločica bez prethodne izrade veze
U upravljaču izvorima podataka sada se direktno dodaje XYZ sloj pločica bez prethodne nove veze.

Tako se povremeni XYZ slojevi lako dodaju na kartu bez zatrpavanja liste sačuvanih veza.

![image27](images/entries/1e5a07f058db3b16265d94f6e535ac7c79664bcd.gif)

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: SQL dnevnik OGR dobavljača
Pošto GDAL sada podržava povratne pozive za beleženje upita SQLite slojeva, QGIS to koristi za dnevnik upita u alatkama za otklanjanje grešaka.

Dostupno je za OGR SQLite izvore, odnosno SpatiaLite/GPKG.

Ovu mogućnost je razvio [Alessandro Pasotti](https://github.com/elpaso)
### Mogućnost: Podrška za S3 skladište u oblaku
S3 kompatibilna skladišta, poput AWS S3 i MinIO, sada omogućavaju pristup i čuvanje spoljnih datoteka preko interfejsa za spoljne priloge u oblaku.

Nova QGIS metoda autentifikacije „AWS S3” podržava povezivanje preko S3 protokola.

Razvoj ove mogućnosti finansirala je Métropole Grand Lyon\*\*

Ovu mogućnost je razvio [Jacky Volpes](https://github.com/Djedouas)
### Mogućnost: WMTS slojevi prilagođeni rezoluciji sa automatskim uvećavanjem
WMTS slojevi sada mogu uzeti u obzir rezoluciju ekrana uređaja u tačkama po inču (DPI) i uvećati rezoluciju pločica na ekranima visoke gustine.

U dijalog novog WMS/WMTS servera dodato je kombinovano polje odnosa piksela WMTS pločica. QGIS tako automatski povećava ili smanjuje preuzete pločice prema DPI-ju iscrtavanja.

Pri automatskom uvećavanju preporučuje se glatka transformacija rasterskih slika

![image28](images/entries/a921de87af46b4774b94bd632e704527f840ea55.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Uklanjanje neodržavanog SAGA dobavljača iz QGIS instalacija
Ovaj dobavljač nije održavan i ne radi sa novijim SAGA verzijama. Korisnicima se preporučuje spoljni dodatak „Processing Saga NextGen”.

Posle mnogo godina rasprave, vreme je da se ugrađeni dobavljač ukloni!

Ovu mogućnost je razvio [Nyall Dawson](https://github.com/nyalldawson)
### Mogućnost: Bolja podrška WFS slojeva nepoznatog tipa geometrije
QGIS WFS dobavljač sada proverava odgovor GetCapabilities zahteva za WFS 2.0 radi proširenih funkcija filtera `IsPoint`, `IsCurve` i `IsSurface`.

Pri dodavanju takvog sloja prikazuje se dijalog izbora stavki za dodavanje.

Korisnik može izabrati jedan ili više slojeva tipa `NoGeometry`, `MultiPoint`, `MultiCurve`, `MultiSurface`, `GeometryCollection`.

![image32](images/entries/2068734219e240ca90b22435ca1381f3c8e4b9ef.webp)

Razvoj ove mogućnosti finansirala je [QGIS-DE korisnička grupa](https://qgis.de)

Ovu mogućnost je razvio [Even Rouault](https://github.com/rouault)
## QGIS Server
### Mogućnost: Promenljiva okruženja QGIS_APPLICATION_FULL_NAME
Definisana je metoda `QgsApplication::applicationFullName()` za PostgreSQL `application_name` i QGIS serverski dnevnik.

Za QGIS Server može se zadati `QGIS_SERVER_APPLICATION_NAME`, koji ima prednost nad `QGIS_APPLICATION_FULL_NAME`.

Vrednost se može zadati i promenljivom `/qgis/application_full_name` u datoteci serverskih podešavanja.

Podrazumevana vrednost određuje se izrazom `QgsApplication::applicationName()+' '+QgsApplication::platform()`.

Razvoj ove mogućnosti finansirao je [3liz](https://3liz.com)

Ovu mogućnost je razvio [rldhont](https://github.com/rldhont)
### Mogućnost: GeoJSON podrška za WFS DescribeFeatureType
JSON je dodat kao izlazni format DescribeFeatureType zahteva QGIS Server WFS-a. Iako to WFS specifikacija izričito ne zahteva, odgovori sada mogu odgovarati drugim dobavljačima, poput GeoServer-a.

Razvoj ove mogućnosti finansirala je [opština Kristianstad](https://www.kristianstad.se/)

Ovu mogućnost je razvio [David Marteau](https://github.com/dmarteau)
## Додаци
### Mogućnost: Uključivanje, isključivanje i filtriranje pravila topološke provere
Dodatak topološke provere dobio je bolje upravljanje pravilima i filtriranje velikih skupova grešaka. Interfejs je usklađen sa novijim QGIS izdanjima, uz grupno brisanje i isključivanje pravila.

Dijalog pravila sada ima polja za potvrdu uz svako pravilo, koja ga uključuju ili isključuju pri proveri *bez uklanjanja*. Tako se može proveriti samo podskup, uz očuvanje ostalih pravila.

Panel topološke provere ima novo kombinovano polje ispod trake alatki za brzo filtriranje grešaka prema tipu. Podrazumevano se i dalje prikazuju svi tipovi.

![image29](images/entries/52e54d9f31a12f024d3c452ecbc77fb3278c18e4.webp)

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
## Mogućnosti programiranja
### Mogućnost: Unapređenja QgsExifTools
Klasa QgsExifTools dobila je nove funkcije:
- `readTag()` i `readTags()` sada podržavaju Xmp oznake metapodataka
- Nova funkcija `tagImage()` dodaje pojedinačne oznake metapodataka slici, pored postojeće `geoTagImage()`

Ovu mogućnost je razvio [Mathieu Pellerin](https://github.com/nirvn)
### Mogućnost: Pametnije automatsko dopunjavanje zagrada u uređivačima koda
Ranija opcija `autoCloseBracket` Python konzole imala je ograničenja, uključujući dostupnost samo u konzoli i uređivaču skripti.

Dopunjavanje je prošireno na druge uređivače, poput izraza, makroa projekta i skripti. Ponašanje `autoCloseBracket` bliže je savremenim razvojnim okruženjima, a nova opcija `autoSurround` okružuje izabrani tekst sledećim znakovima:
- vitičaste zagrade: `{}`
- uglaste zagrade: `[]`
- oble zagrade: `()`
- dvostruki navodnik: `"`
- jednostruki navodnik: `'`
- obrnuti navodnici: ``\`
- zvezdica: `*`

Osim za obrnuti navodnik i zvezdicu, autoCloseBracket radi i pri unosu novog sadržaja bez izabranog teksta.

Automatsko dopunjavanje podrazumevano je uključeno u novim izdanjima, uz novi interfejs za precizna podešavanja.

![image30](images/entries/2ed531d2789b12d258d1503c8fb74e396f06e63d.webp)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
### Mogućnost: Radnja promene komentara u ugrađenoj Python konzoli
Odvojene radnje dodavanja i uklanjanja komentara zamenjene su jednom radnjom promene komentara, dostupnom i u uređivaču skripti obrade.

Time se rad usklađuje sa okruženjima poput VSCode-a.

Podrazumevana prečica je `Ctrl+:`

Radnja je dostupna i u **uređivaču makroa projekta** i **izraza**, ali samo prečicom `Ctrl+:`, bez dugmeta u interfejsu.

![image31](images/entries/fb255d60095471377459f1c6907df83e6f54bea4.gif)

Ovu mogućnost je razvio [Yoann Quenach de Quivillic](https://github.com/YoannQDQ)
## Značajne ispravke
### Mogućnost: Ispravke grešaka koje je uradio Even Rouault
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Zadatak: uzeti u obzir GDT_Int8 | [#50907](https://github.com/qgis/QGIS/issues/50907) | [PR #51586](https://github.com/qgis/QGIS/pull/51586) | [PR #51602](https://github.com/qgis/QGIS/pull/51602) |
| Zadatak: uzeti u obzir GDT_Int8 | [#50907](https://github.com/qgis/QGIS/issues/50907) | [PR #51587](https://github.com/qgis/QGIS/pull/51587) | Није доступно |
| MultiLineString iz OpenFileGDB-a nestaje pri zumiranju | [#32534](https://github.com/qgis/QGIS/issues/32534) | [GDAL PR 7137](https://github.com/OSGeo/gdal/pull/7137) |  |
| DATETIME: pogrešna vremenska zona za UTC u tabeli atributa | [#48393](https://github.com/qgis/QGIS/issues/48393) | [PR #51625](https://github.com/qgis/QGIS/pull/51625) | [PR #51645](https://github.com/qgis/QGIS/pull/51645) |
| distutils je zastareo, ali se i dalje koristi | [#51532](https://github.com/qgis/QGIS/issues/51532) | [PR #51630](https://github.com/qgis/QGIS/pull/51630) | [PR #51644](https://github.com/qgis/QGIS/pull/51644) |
| Uvoz podataka u datotečnu geobazu napravljenu u QGIS-u | [#51435](https://github.com/qgis/QGIS/issues/51435) | <https://github.com/nyalldawson/QGIS/pull/36> | Није доступно |
| Uvoz podataka u datotečnu geobazu napravljenu u QGIS-u | [#51435](https://github.com/qgis/QGIS/issues/51435) | [GDAL PR 7147](https://github.com/OSGeo/gdal/pull/7147) | [GDAL PR 7176](https://github.com/OSGeo/gdal/pull/7176) |
| URL OGC API Features kolekcije sa tačkom | [#51663](https://github.com/qgis/QGIS/issues/51663) | [PR #51671](https://github.com/qgis/QGIS/pull/51671) | [PR #51987](https://github.com/qgis/QGIS/pull/51987) |
| CityGML uvoz ne radi sa LoD2 datotekama | [#51647](https://github.com/qgis/QGIS/issues/51647) | [GDAL PR 7168](https://github.com/OSGeo/gdal/pull/7168) | Није доступно |
| Neispravni slojevi pri izradi nove tabele u GPKG-u iz drugog programa | [#51721](https://github.com/qgis/QGIS/issues/51721) | [GDAL PR 7174](https://github.com/OSGeo/gdal/pull/7174) | Није доступно |
| Čuvanje izmena sloja posle dodavanja poligonskog objekta briše dodate poligone ako nemaju atribute | [#51247](https://github.com/qgis/QGIS/issues/51247) | [GDAL PR 7184](https://github.com/OSGeo/gdal/pull/7184) | [GDAL PR 7188](https://github.com/OSGeo/gdal/pull/7188) |
| GIS pogrešno transformiše koordinate | [#51792](https://github.com/qgis/QGIS/issues/51792) | [proj PR 3621](https://github.com/OSGeo/PROJ/pull/3621) | Није доступно |
| Neke verzije QGIS-a ne mogu da obrade GeoJSON kolone mešanih tipova | [#51911](https://github.com/qgis/QGIS/issues/51911) | Nema: samo istraživanje i preliminarni pokušaj ispravke |  |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Even Rouault](https://www.spatialys.com/)
### Mogućnost: Ispravke grešaka koje je uradio Alessandro Pasotti
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Dodavanje reda ne radi sa Postgres identity kolonama čiji nazivi imaju mnogo znakova | [#51563](https://github.com/qgis/QGIS/issues/51563) | [PR #51641](https://github.com/qgis/QGIS/pull/51641) | [PR #52059](https://github.com/qgis/QGIS/pull/52059) |
| Ako se neki slojevi ne mogu identifikovati, QGIS Server WMS GetFeatureInfo vraća LayerNotQueryable | [#51613](https://github.com/qgis/QGIS/issues/51613) | [PR #51646](https://github.com/qgis/QGIS/pull/51646) (tests only, cannot reproduce) | Није доступно |
| Istraživanje i dijagnostika: greška ili novo ponašanje podrazumevanih vrednosti polja u QGIS-u 3.28.X | [#51543](https://github.com/qgis/QGIS/issues/51543) | Zatražena povratna informacija od prvobitnog autora mogućnosti |  |
| \[ogr dobavljač\] Čuvanje velikog CSV-a je veoma sporo kada se mora ažurirati cela datoteka, na primer pri dodavanju polja | [#51668](https://github.com/qgis/QGIS/issues/51668) | [PR #51686](https://github.com/qgis/QGIS/pull/51686) | [PR #51700](https://github.com/qgis/QGIS/pull/51700) |
| Vektorski podaci — stepenovana simbolika — format legende — koristi samo gornju granicu | [#51691](https://github.com/qgis/QGIS/issues/51691) | [PR #51692](https://github.com/qgis/QGIS/pull/51692) | [PR #51696](https://github.com/qgis/QGIS/pull/51696) |
| Neobično ponašanje intervala QgsDoubleSpinbox u stepenovanoj simbolici sa fiksnim intervalom | [#51687](https://github.com/qgis/QGIS/issues/51687) | [PR #51714](https://github.com/qgis/QGIS/pull/51714) | Не |
| Unapred definisane razmere projekta odsecaju se na separatoru hiljada posle ponovnog pokretanja ili otvaranja svojstava | [#51735](https://github.com/qgis/QGIS/issues/51735) | [PR #51749](https://github.com/qgis/QGIS/pull/51749) | [PR #51766](https://github.com/qgis/QGIS/pull/51766) |
| WMS getLegendGraphic poziva grupu umesto sloja kada se više stilizovanih slojeva doda iz pregledača | [#51759](https://github.com/qgis/QGIS/issues/51759) | [PR #51765](https://github.com/qgis/QGIS/pull/51765) | Не |
| overlay_intersects ne radi sa WFS slojem | [#51492](https://github.com/qgis/QGIS/issues/51492) | [PR #51773](https://github.com/qgis/QGIS/pull/51773) | [PR #51793](https://github.com/qgis/QGIS/pull/51793) |
| Višestruko uređivanje tabele atributa ne radi ispravno u verziji \>=3.22 | [#48077](https://github.com/qgis/QGIS/issues/48077) | [PR #51801](https://github.com/qgis/QGIS/pull/51801) | Rizično? |
| Ograničenje izraza ključ/vrednost ne ažurira se | [#51791](https://github.com/qgis/QGIS/issues/51791) | [PR #51804](https://github.com/qgis/QGIS/pull/51804) | [PR #51811](https://github.com/qgis/QGIS/pull/51811) |
| Float polja napravljena u ArcGIS-u pretvaraju se u Real 12, 11 — preciznost je prevelika | [#51849](https://github.com/qgis/QGIS/issues/51849) | Neće biti ispravljeno |  |
| CSV izvor podataka nije ispravno prenet iz verzije 3.16 u 3.22 — projekti više nisu upotrebljivi | [#48587](https://github.com/qgis/QGIS/issues/48587) | [PR #51881](https://github.com/qgis/QGIS/pull/51881) | [PR #51950](https://github.com/qgis/QGIS/pull/51950) |
| Izmene geometrije odbacuju se pri čuvanju kada je uključen filter GPKG sloja | [#51934](https://github.com/qgis/QGIS/issues/51934) | Kod mene radi |  |
| Podrazumevana vrednost vidžeta NULL ne radi jer je prepisuje podrazumevana vrednost kolone baze | [#51818](https://github.com/qgis/QGIS/issues/51818) | Verovatno neće biti ispravljeno — rasprava još traje |  |
| Simbolika jedinstvenih vrednosti rastera ne može se koristiti za celobrojni raster sa jedinom vrednošću 1 | [#51822](https://github.com/qgis/QGIS/issues/51822) | [PR #51975](https://github.com/qgis/QGIS/pull/51975) | [PR #51979](https://github.com/qgis/QGIS/pull/51979) |
| Izrada QgsPolygon u PyQGIS-u ruši program | [#51978](https://github.com/qgis/QGIS/issues/51978) | [PR #52004](https://github.com/qgis/QGIS/pull/52004) | Treba uraditi |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.qcooperative.net/)
### Mogućnost: Ispravke grešaka koje je uradio Julien Cabieces
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Pojednostavljivanje površinom gubi Z i M vrednosti | [#50742](https://github.com/qgis/QGIS/issues/50742) | [PR #51695](https://github.com/qgis/QGIS/pull/51695) | [PR #51742](https://github.com/qgis/QGIS/pull/51742) |
| NULL vrednost prikazuje se kao NULL HTML veza u vidžetu datoteke | [#50892](https://github.com/qgis/QGIS/issues/50892) | [PR #51770](https://github.com/qgis/QGIS/pull/51770) | [PR #51775](https://github.com/qgis/QGIS/pull/51775) |
| Tabela uređivača temena prikazuje pogrešne kolone u QGIS-u 3.28 | [#51433](https://github.com/qgis/QGIS/issues/51433) | [PR #51774](https://github.com/qgis/QGIS/pull/51774) | [PR #51986](https://github.com/qgis/QGIS/pull/51986) |
| Kopiranje objekata u PostgreSQL sloj ne kopira vrednost istoimenog atributa | [#51121](https://github.com/qgis/QGIS/issues/51121) | Neće biti ispravljeno |  |
| Pad pri promeni stila sa generatora geometrije na pomeranje tačaka | [#51070](https://github.com/qgis/QGIS/issues/51070) | [PR #51784](https://github.com/qgis/QGIS/pull/51784) | Treba uraditi |
| Ispravka parametra trust koji se ne čuva niti čita | nije prijavljeno | [PR #51854](https://github.com/qgis/QGIS/pull/51854) | Treba uraditi |
| Oznaka severa: birač datoteke prilagođenog SVG-a ne radi ispravno | [#51850](https://github.com/qgis/QGIS/issues/51850) | [PR #51882](https://github.com/qgis/QGIS/pull/51882) | [PR #51949](https://github.com/qgis/QGIS/pull/51949) |
| Dijalog filtera vektorskih slojeva u uređivanju i dalje se otvara ikonicom filtera u meniju slojeva | [#51816](https://github.com/qgis/QGIS/issues/51816) | [PR #51884](https://github.com/qgis/QGIS/pull/51884) | [PR #51990](https://github.com/qgis/QGIS/pull/51990) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Julien Cabieces](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Sandro Santilli
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| CI ne prolazi posle izmene src/test/qgistest.h | [#51917](https://github.com/qgis/QGIS/issues/51917) |  |  |
| TestQgsTileDownloadManager::testIdleThread je nestabilan | [#48927](https://github.com/qgis/QGIS/issues/48927) | [PR #51916](https://github.com/qgis/QGIS/pull/51916) |  |
| Pad pri izlasku sa statičkim `QgsCoordinateReferenceSystem` | [#51893](https://github.com/qgis/QGIS/issues/51893) | [PR #51891](https://github.com/qgis/QGIS/pull/51891) | [PR #51954](https://github.com/qgis/QGIS/pull/51954) |
| Omogućavanje preskakanja testova zavisnih od PostgreSQL-a tokom izvršavanja | [Rasprava u PR #51891](https://github.com/qgis/QGIS/pull/51891#discussion_r1109132667) | [PR #51910](https://github.com/qgis/QGIS/pull/51910) | Није доступно |
| Ne odbacivati geometrijske atribute bez SRID-a | [#49380](https://github.com/qgis/QGIS/issues/49380#issuecomment-1282913470) | [PR #51885](https://github.com/qgis/QGIS/pull/51885) | [PR #51997](https://github.com/qgis/QGIS/pull/51997) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Sandro Santilli (strk)](https://strk.kbt.io/)
### Mogućnost: Ispravke grešaka koje je uradio Jean Felder
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| WMS getcapabilities se ruši na dimenzionim podacima bez vrednosti | nije prijavljeno | [PR #51930](https://github.com/qgis/QGIS/pull/51930) | [PR #51933](https://github.com/qgis/QGIS/pull/51933) |
| \[3D\] Ispravka zamene Y i Z u point3dsymbolwidget | nije prijavljeno | [PR #51855](https://github.com/qgis/QGIS/pull/51855) | [PR #51938](https://github.com/qgis/QGIS/pull/51938) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jean Felder](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Jacky Volpes
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Nedostaje ikonica „Sačuvaj stil…” u panelu stila sloja | [#51515](https://github.com/qgis/QGIS/issues/51515) | [PR #52037](https://github.com/qgis/QGIS/pull/52037) | Rizično? |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Jacky Volpes](https://oslandia.com/)
### Mogućnost: Ispravke grešaka koje je uradio Stefanos Natsis
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Prevlačenje oblaka tačaka iz pregledača dodaje sloj dvaput | nije prijavljeno | [PR #51685](https://github.com/qgis/QGIS/pull/51685) |  |
| Otvaranje više od 16 vektorskih slojeva odjednom izaziva pad | nije prijavljeno | [PR #51782](https://github.com/qgis/QGIS/pull/51782) |  |
| Pad pri pokušaju deljenja linije tačkom | [#51501](https://github.com/qgis/QGIS/issues/51501) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| QGIS 3.26 se ruši pri deljenju linijom. | [#50948](https://github.com/qgis/QGIS/issues/50948) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| Linijska geometrija sa dimenzijom Z ne može da se podeli u temenu | [#49403](https://github.com/qgis/QGIS/issues/49403) | [PR #51797](https://github.com/qgis/QGIS/pull/51797) | [PR #51951](https://github.com/qgis/QGIS/pull/51951) |
| Postojeće lepljenje stila na više slojeva ne radi kroz meni „Sloj / Nalepi stil”. | [#25214](https://github.com/qgis/QGIS/issues/25214) | [PR #51799](https://github.com/qgis/QGIS/pull/51799) |  |
| Kopiranje atributa ili atributa objekta ne vraća vrednost ako je ona URI | [#26899](https://github.com/qgis/QGIS/issues/26899) | [PR #51803](https://github.com/qgis/QGIS/pull/51803) |  |
| Alatka za deljenje pokušava da deli i bez digitalizovanih tačaka | nije prijavljeno | [PR #51831](https://github.com/qgis/QGIS/pull/51831) | [PR #51955](https://github.com/qgis/QGIS/pull/51955) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Stefanos Natsis](https://www.lutraconsulting.co.uk/)
### Mogućnost: Ispravke grešaka koje je uradio Nyall Dawson
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Ispravka interpoliranog linijskog sloja simbola za konture poligona | Neprijavljeno | [PR #52030](https://github.com/qgis/QGIS/pull/52030) | [PR #52032](https://github.com/qgis/QGIS/pull/52032) |
| \[obrada\] Sprečavanje neuhvaćenih izuzetaka pri generisanju GDAL komandi za neispravne slojeve | [#51958](https://github.com/qgis/QGIS/issues/51958) | [PR #51994](https://github.com/qgis/QGIS/pull/51994) | [PR #52001](https://github.com/qgis/QGIS/pull/52001) |
| Ne koristiti naučni zapis pri generisanju gdal_translate komande iz georeferencera | [#51813](https://github.com/qgis/QGIS/issues/51813) | [PR #51993](https://github.com/qgis/QGIS/pull/51993) | [PR #52071](https://github.com/qgis/QGIS/pull/52071) |
| Trenutna primena promena preciznosti i sufiksa oznaka preliva boja kada je uključena automatska primena | Neprijavljeno | [PR #51989](https://github.com/qgis/QGIS/pull/51989) | Nije odgovarajuće |
| \[obrada\] Ispravka izuzetka pri zadavanju izlaznih datoteka grupne obrade posle uklanjanja redova | [#51664](https://github.com/qgis/QGIS/issues/51664) | [PR #51988](https://github.com/qgis/QGIS/pull/51988) | [PR #51998](https://github.com/qgis/QGIS/pull/51998) |
| \[obrada\] Ispravno rukovanje algoritmima bez dobavljača | [#51971](https://github.com/qgis/QGIS/issues/51971) | [PR #51985](https://github.com/qgis/QGIS/pull/51985) | [PR #51999](https://github.com/qgis/QGIS/pull/51999) |
| Nan vrednosti z ne treba isecati iz iscrtanih geometrija | [#51796](https://github.com/qgis/QGIS/issues/51796) | [PR #51984](https://github.com/qgis/QGIS/pull/51984) | [PR #51996](https://github.com/qgis/QGIS/pull/51996) |
| Ne preuzimati ceo COG lokalno radi određivanja opcija otvaranja | Neprijavljeno | [PR #51982](https://github.com/qgis/QGIS/pull/51982) | Nije odgovarajuće |
| Ispravka gubitka prve boje lineburst slojeva simbola u interfejsu | [#51942](https://github.com/qgis/QGIS/issues/51942) | [PR #51952](https://github.com/qgis/QGIS/pull/51952) | [PR #51968](https://github.com/qgis/QGIS/pull/51968) |
| Ispravka neefikasnog prolaska kroz vektore kada nijedno pravilo ne odgovara tekućoj razmeri karte | Neprijavljeno | [PR #51904](https://github.com/qgis/QGIS/pull/51904) | Nije odgovarajuće |
| Ispravka logike potpunog resetovanja modela tabele atributa posle promene atributa | Neprijavljeno | [PR #51890](https://github.com/qgis/QGIS/pull/51890) | [PR #51892](https://github.com/qgis/QGIS/pull/51892) |
| Ispravka postavljanja oznaka obima sa HTML oblikovanjem | [#51829](https://github.com/qgis/QGIS/issues/51829) | [PR #51840](https://github.com/qgis/QGIS/pull/51840) | [PR #51868](https://github.com/qgis/QGIS/pull/51868) |
| Ispravka gubitka podataka u dodatnim kolonama geometrije pri prikazu obrasca atributa | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51863](https://github.com/qgis/QGIS/pull/51863) | Nije odgovarajuće |
| Ispravka gubitka podataka pri korišćenju dodatnih kolona geometrije u alatkama obrade | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51846](https://github.com/qgis/QGIS/pull/51846) | Nije odgovarajuće |
| Ispravno pretvaranje geometrijskih vrednosti polja | [#49380](https://github.com/qgis/QGIS/issues/49380) | [PR #51845](https://github.com/qgis/QGIS/pull/51845) | [PR #51859](https://github.com/qgis/QGIS/pull/51859) |
| Prikaz ikonice za geometrijska polja | Neprijavljeno | [PR #51844](https://github.com/qgis/QGIS/pull/51844) | Nije odgovarajuće |
| Ispravka geometrijskih polja koja se pogrešno prikazuju kao tip „raspon” u listi | Neprijavljeno | [PR #51842](https://github.com/qgis/QGIS/pull/51842) | [PR #51860](https://github.com/qgis/QGIS/pull/51860) |
| Ispravan CRS za QgsMapCanvas u slotovima povezanim sa extentsChanged pri promeni CRS-a prikaza | [#51833](https://github.com/qgis/QGIS/issues/51833) | [PR #51841](https://github.com/qgis/QGIS/pull/51841) | [PR #51873](https://github.com/qgis/QGIS/pull/51873) |
| Ispravka ponašanja array_remove_all pri uklanjanju null vrednosti iz niza | [#51820](https://github.com/qgis/QGIS/issues/51820) | [PR #51838](https://github.com/qgis/QGIS/pull/51838) | [PR #51869](https://github.com/qgis/QGIS/pull/51869) |
| Bolje ažuriranje upita virtuelnog sloja bez gubitka svih svojstava sloja | [#51118](https://github.com/qgis/QGIS/issues/51118) | [PR #51780](https://github.com/qgis/QGIS/pull/51780) | [PR #51872](https://github.com/qgis/QGIS/pull/51872) |
| \[rasporedi\] Lepše oblikovanje brojeva dinamičkih oznaka razmere karte | [#51764](https://github.com/qgis/QGIS/issues/51764) | [PR #51768](https://github.com/qgis/QGIS/pull/51768) | Nije moguće |
| Ponovno omogućavanje izostavljanja separatora grupa u format_number | Neprijavljeno | [PR #51761](https://github.com/qgis/QGIS/pull/51761) | [PR #51763](https://github.com/qgis/QGIS/pull/51763) |
| Pamćenje sklopljenog stanja grupe iscrtavača vektorskog sloja | Neprijavljeno | [PR #51719](https://github.com/qgis/QGIS/pull/51719) | Nije odgovarajuće |
| Pri isključivanju grupnog iscrtavanja slojeva ukloniti režime mešanja sa isecanjem iz podređenih slojeva | [#51358](https://github.com/qgis/QGIS/issues/51358) | [PR #51707](https://github.com/qgis/QGIS/pull/51707) | Previše nametljivo |
| Ispravka pogrešnog georeferenciranja slika | [#51699](https://github.com/qgis/QGIS/issues/51699) | [PR #51705](https://github.com/qgis/QGIS/pull/51705) | [PR #51736](https://github.com/qgis/QGIS/pull/51736) |
| Ispravka pada pri prikazu oblačića pomoći neispravnih slojeva | Neprijavljeno | [PR #51703](https://github.com/qgis/QGIS/pull/51703) | [PR #51708](https://github.com/qgis/QGIS/pull/51708) |
| Ispravka nevidljivih oblačića karte za vektorske slojeve bez HTML opcije | Neprijavljeno | [PR #51702](https://github.com/qgis/QGIS/pull/51702) | Nije pogođeno |
| Ispravka izrade GeoPDF-a sa izvezenim temama koje sadrže kose crte | [#51480](https://github.com/qgis/QGIS/issues/51480) | [PR #51633](https://github.com/qgis/QGIS/pull/51633) | [PR #51677](https://github.com/qgis/QGIS/pull/51677) |
| Izbegavanje ponovne provere prisustva simbola pri izmenama legende koje ne utiču na simbole vidljive na karti | [#51455](https://github.com/qgis/QGIS/issues/51455) | [PR #51681](https://github.com/qgis/QGIS/pull/51681) | [PR #51738](https://github.com/qgis/QGIS/pull/51738) |
| Optimizacija filtriranja legende prema karti i izrazu | [#51233](https://github.com/qgis/QGIS/issues/51233) | [PR #51675](https://github.com/qgis/QGIS/pull/51675) | Previše rizično |
| \[georeferencer\] Ispravka upozorenja o nedostajućem izlaznom nazivu koje se ne prikazuje u svim slučajevima | Neprijavljeno | [PR #51673](https://github.com/qgis/QGIS/pull/51673) | [PR #51739](https://github.com/qgis/QGIS/pull/51739) |
| Obezbeđivanje preuzimanja geometrije kada se u izrazu koriste promenljive \@geometry/@feature | [#50791](https://github.com/qgis/QGIS/issues/50791) | [PR #51655](https://github.com/qgis/QGIS/pull/51655) | [PR #51678](https://github.com/qgis/QGIS/pull/51678) |
| Ispravka generisanja rasterskih visinskih profila za potpuno horizontalne i vertikalne linije | [#51196](https://github.com/qgis/QGIS/issues/51196) | [PR #51637](https://github.com/qgis/QGIS/pull/51637) | [PR #52072](https://github.com/qgis/QGIS/pull/52072) |
| Procentno kodiranje tekstualnih vrednosti pri izradi i ažuriranju polja ArcGIS servisa objekata | [#51509](https://github.com/qgis/QGIS/issues/51509) | [PR #51636](https://github.com/qgis/QGIS/pull/51636) | [PR #51654](https://github.com/qgis/QGIS/pull/51654) |
| Ispravka prevlačenja u GDB koje pomera kolone za jedno mesto | [#51435](https://github.com/qgis/QGIS/issues/51435) | [PR #51634](https://github.com/qgis/QGIS/pull/51634) | [PR #51969](https://github.com/qgis/QGIS/pull/51969) |
| Opcija nepravilnih vremenskih koraka pri izvozu animacija karte | [#51546](https://github.com/qgis/QGIS/issues/51546) | [PR #51632](https://github.com/qgis/QGIS/pull/51632) | [PR #51638](https://github.com/qgis/QGIS/pull/51638) |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [Nyall Dawson](https://north-road.com/)
### Mogućnost: Ispravke grešaka koje je uradio David Signer
| Naziv greške | URL prijave na issues.qgis.org, ako postoji | URL izmene (GitHub) | Izmena preneta u verziju 3.28 (GitHub) |
| --- | --- | --- | --- |
| Nedostaje WMS simbol legende za simboliku „Metri pri razmeri” i projektovani CRS | [#50366](https://github.com/qgis/QGIS/issues/50366) | [PR #52015](https://github.com/qgis/QGIS/pull/52015) |  |
| Prikaz obrasca tabele atributa gubi indeks pri promeni zavisnog sloja | [#43902](https://github.com/qgis/QGIS/issues/43902) | [PR #52046](https://github.com/qgis/QGIS/pull/52046) |  |
| Prikaz obrasca tabele atributa gubi indeks pri promeni žutog izbora | neprijavljeno | [PR #52045](https://github.com/qgis/QGIS/pull/52045) |  |
| Objekti uređivača relacija više ne mogu da se izaberu | neprijavljeno | [PR #51914](https://github.com/qgis/QGIS/pull/51914) | Nije pogođeno |

Razvoj ove mogućnosti finansirao je [QGIS.ORG (donacijama i članstvom pokrovitelja)](https://qgis.org/)

Ovu mogućnost je razvio [David Signer](https://opengis.ch/)

{{<content-end >}}
