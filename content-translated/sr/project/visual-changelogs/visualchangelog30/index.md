---
HasBanner: false
draft: false
releaseDate: '2018-02-23'
section: project
sidebar: true
title: Dnevnik izmena za QGIS 3.0
type: visual-changelog

---
{{<content-start >}}
# Dnevnik izmena za QGIS 3.0{#changelog30 }
![image1](images/projects/8c7c6c5ded71fa7284d9e31144e2c0cdb02059ee.png)

Datum objavljivanja: 2018-02-23

Najveće QGIS izdanje do sada! QGIS 3.0 temeljno prerađuje i uređuje naš omiljeni GIS otvorenog koda. Donosi ogroman broj promena, čije glavne novine predstavljamo ovde. Podsećamo da je QGIS projekat otvorenog koda: ako možete, podržite ga [donacijama](http://www.qgis.org/en/site/getinvolved/donations.html?highlight=donate), [sponzorstvom](http://www.qgis.org/en/site/getinvolved/governance/sponsorship/sponsorship.html) ili doprinosom kodu, dokumentaciji, sajtu i drugim delovima.

**Zahvalnice**

Zahvaljujemo programerima, autorima dokumentacije, testerima i svim ljudima koji dobrovoljno ulažu vreme i trud ili finansiraju druge da to rade. QGIS zajednica vam želi prijatan rad sa ovim izdanjem! Ako želite da poklonite vreme, novac ili se drugačije uključite u unapređivanje QGIS-a, posetite [qgis.org](https://qgis.org) i pridružite nam se!

QGIS podržavaju donatori i sponzori. Spisak donatora koji su uplatili veće ili manje priloge nalazi se na [listi donatora](https://qgis.org/en/site/about/sponsorship.html#list-of-donors). Za zvanično sponzorstvo posetite [stranicu o sponzorstvu](https://qgis.org/en/site/about/sponsorship.html#sponsorship). Podrška finansira polugodišnje sastanke programera, infrastrukturu i ispravke grešaka. Potpuna lista sadašnjih sponzora nalazi se u nastavku — veliko hvala svima!

QGIS je slobodan softver i nemate nikakvu obavezu da plaćate njegovo korišćenje. Naprotiv, želimo da podstaknemo ljude svuda da ga koriste bez obzira na finansijski ili društveni položaj. Verujemo da će dostupnost alatki za odlučivanje o prostoru doprineti boljem društvu za celo čovečanstvo.

{{<table-of-contents >}}
## Sponzori QGIS verzije 3.0
{{<fund type="changelog" relativeImgPath=true >}}
### Mogućnost: Uklanjanje dodatka dxf2shp
Ova funkcija dostupna je u OGR-u, pa zaseban QGIS dodatak više nije potreban
### Mogućnost: Uklanjanje neodržavanog dodatka za Oracle rastere
### Mogućnost: Uklanjanje TauDEM dobavljača iz osnovne Obrade
TauDEM je specifičan skup alatki koji zahteva dodatne instalacije. Zato je izdvojen u zasebnog dobavljača, radi manjeg osnovnog koda i lakšeg održavanja.
### Mogućnost: Više pomoći i podešavanje lokacije datoteka pomoći
Dodato je više dugmadi pomoći u algoritmima i dijalozima, koja vode na mrežnu QGIS dokumentaciju.

Može se koristiti kontekstna pomoć sa interneta, mreže organizacije ili lokalnog računara, uz kombinovanje izvora.

![image112](images/entries/7c17e43c0c6738c9588f3bef149ca7f3d8a13948.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Prenos vidžeta Photo, WebView i FileName u Attachment
![image113](images/entries/d2e949a9804de76d196af6e58996165d01350fec.jpeg.400x300_q85_crop.webp)
### Mogućnost: Uklanjanje dobavljača otb i lidartools iz Obrade
Razvijaće se dobavljači u dodacima koji mogu pratiti životni ciklus spoljnog softvera.
## Korisnički interfejs
### Mogućnost: Plutajući paneli sa karticama
Za izgradnje sa qt \> 5.6 više plutajućih panela može se smestiti u isti prozor, kao kartice <https://woboq.com/blog/qdockwidget-changes-in-56.html>

![image66](images/entries/02137f3073c3f8a32bc505bd4916a8df751db79f.gif)
### Mogućnost: Precizno zumiranje točkićem miša
Neki pokazivački uređaji, naročito na Mac-u, imaju finiju rezoluciju i šalju česte događaje točkića sa manjim pomerajima. Brzo zumiranje njima nije bilo upotrebljivo, što je ispravljeno u 3.0.

Ovu mogućnost razvio je Matthias Kuhn
### Mogućnost: Pretraga u dijalogu prečica
Pretraga prema nazivu radnje i prečici

![image67](images/entries/5f9439417546fff26fe410b5a860a7680b07c53e.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Traka pretraživača
Traka pretraživača je brz, uvek dostupan, opšti i proširiv mehanizam pretrage u donjem levom uglu QGIS-a.

Trenutno traži algoritme, radnje i nazive slojeva, a može i izabrati objekat aktivnog sloja unosom vrednosti atributa.

Lako se proširuje, pa svako može napraviti QgsLocatorFilter za nacionalni servis geokodiranja ili druge mrežne pretrage i baze.

![image68](images/entries/c5eba5f5e5a6745d1a81df88eb55f01a68fcc1ad.gif)

Ovu mogućnost razvio je Nyall Dawson
### Mogućnost: Više neposrednog uređivanja bez blokiranja
- skaliranje u jedinicama karte
- uređivači ColorBrewer i ograničenih nasumičnih preliva
- neposredno uređivanje boja liste u panelu stilova
- neposredno uređivanje boja i simbola u rasporedu

sada prikazano unutar panela stilova
### Mogućnost: Korisničke šeme boja u menijima
Korisnici mogu odrediti da li se njihove šeme pojavljuju u padajućim menijima dugmadi boja.

Podešava se na kartici lista birača boja. Dodajte šemu i u njenom meniju uključite „Prikaži u dugmadima”.

Korisno je za česte palete koje želite odmah dostupne u meniju boja.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Boja strelice severa u prikazu karte
Podešavanje boje dodato je svim ukrasnim strelicama severa prikaza karte.

![image69](images/entries/6a3fa6fb065a02defaa42440f301847e8fbbeb75.jpg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Unapređeno čuvanje prikaza karte kao slike
Čuvanje prikaza karte kao slike prošireno je trenutnim podešavanjem razmere, rezolucije i obuhvata. Obuhvat se može ograničiti odnosom visine i širine. Dodato je čuvanje kao PDF za brz izvoz nezavisan od rezolucije.

![image70](images/entries/a2adf1e9930f23fa739e68a6e2c55e1b553867b9.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann (delimično finansiranje)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Uključivanje i isključivanje vidljivosti otvorenih panela glavnog prozora
Dostupno kroz meni Prikaz — Promeni vidljivost panela ili prečicom **Ctrl+Tab**

![image71](images/entries/68249b50c2813f4b204cb0305587b2850e7cd61e.gif)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Dosledniji korisnički interfejs
Rad finansiran QGIS grantom za ujednačavanje kontrola interfejsa završen je i objedinjen u razvojnu granu. Obuhvata:
- Sav API za **providnost/neprozirnost/alfa** ujednačen je na **setOpacity()** i **opacity()**. Metode primaju broj dvostruke preciznosti od 0 za providno do 1 za neprozirno, u skladu sa Qt API-jem.
- Napravljen je **novi QgsOpacityWidget**, koji se koristi svuda gde se podešava neprozirnost radi doslednog izgleda i ponašanja.
- **Rotacija** je ujednačena u API-ju i interfejsu: uvek je u smeru kazaljke na satu. Svi vidžeti prihvataju vrednosti od -360 do 360.
- Projekti 2.x sa rotacijom oznaka i rotacijom definisanom podacima automatski se **nadograđuju** pri otvaranju u 3.0
- API razmere ujednačen je širom QGIS-a. **Uklonjena je zbunjujuća mešavina imenilaca razmere i stvarnih razmera**: svuda se koriste imenioci. Svi pozivi raspona sada imaju isto značenje najmanje i najveće razmere, uz jasnu API dokumentaciju.
- Sve kontrole razmere koriste standardne vidžete radi doslednosti interfejsa
- Oznake sada koriste istu definiciju najmanje i najveće razmere kao ostatak interfejsa, uz automatsku nadogradnju projekata u 3.0.
- Ispravljena je većina preostalih grešaka razmere, uključujući granice zasnovane na pravilima

Hvala QGIS upravnom odboru projekta i donatorima na finansiranju i omogućavanju ovog rada!

Razvoj ove mogućnosti finansirali su sponzori i donatori QGIS-a

Ovu mogućnost razvio je [Nyall Dawson](https://north-road.com)
### Mogućnost: Otvaranje slojeva u jednoj grupi
Više podslojeva sada možete otvoriti u istoj grupi legende.

![image72](images/entries/a64155774fee81370dfb5a786cf7386bffb7a089.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Kartoza](http://www.kartoza.com)

Ovu mogućnost razvio je [Etienne Trimaille](https://github.com/Gustry)
## 3D mogućnosti
### Mogućnost: 3D prikaz karte i generisanje terena
QGIS ima potpuno novi ugrađeni 3D prikaz! Prikazuje 2D kartu iz slojeva projekta preko terena. Teren je podrazumevano ravan, ali digitalni model visina iz rastera može dati visinske podatke.

Izaberite Prikaz — Novi 3D prikaz karte za novi usidrivi vidžet. Kontrole su kao u 2D prikazu: prevlačenje za pomeranje, točkić za zumiranje ili strelice tastature. Kamera se dodatno rotira i naginje:
- prevlačenjem uz pritisnuto srednje dugme miša
- držanjem Shift i prevlačenjem levim dugmetom
- držanjem Shift i korišćenjem strelica gore/dole/levo/desno

![image121](images/entries/86e6303419d84812266eada5327e74dbc6d507a4.jpg.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [QGIS.ORG](https://qgis.org/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: 3D iscrtavači slojeva karte
Podrazumevano se slojevi iscrtavaju kao 2D slike preko terena. Za potpuniji 3D prikaz mogu se podesiti 3D iscrtavači pojedinih slojeva. Podaci se tada prikazuju kao stvarni 3D objekti, trenutno za sve tipove vektorskih geometrija: tačke, linije i poligone. Primeri bolje vizuelizacije su:
- izvlačenje poligonskih obrisa zgrada, uz visinu opciono definisanu podacima, radi 3D izgleda
- prikaz lokacija stabala 3D simbolima, jednostavnim geometrijskim oblicima ili postojećim modelima podržanog formata

Za 3D iscrtavače koristite panel stilova ili novu karticu u svojstvima vektorskog sloja.

![image122](images/entries/311f1b52d068ccca9ef74f9ea1dcba259c7ed674.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [QGIS.ORG](https://qgis.org/)

Ovu mogućnost razvili su [Martin Dobias, Peter Petrik (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Izrazi
### Mogućnost: Nove promenljive izraza
Dodate su promenljive `@project_crs` i `@project_crs_definition` za dobijanje CRS-a tekućeg projekta
### Mogućnost: Nova globalna promenljiva izraza \@qgis_locale
Vraća aktuelna lokalna podešavanja QGIS-a, podrazumevano sistemska. Ako je u QGIS podešavanjima uključena njihova zamena, vraća izabrana lokalna podešavanja.

![image63](images/entries/23e0bd2bc2cd560dad2d2a873e7d9ab98c532fb0.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Nove promenljive izraza za podešavanja karte
    - map_crs, map_crs_definition: retrieves crs details for map
    - map_units: retrieves units for map (eg 'meters','degrees')
    
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Nove funkcije izraza
**Izrazi atlasa**
- **atlas_layerid** i **atlas_layername**: vraćaju ID i naziv tekućeg sloja atlasa.

**Agregatni izrazi**
- **array_agg(expression, group_by, filter)**: Vraća niz agregiranih vrednosti polja ili izraza.

**Izrazi nizova**

Nova grupa funkcija za izradu i obradu nizova, poznatih i kao liste. Redosled vrednosti u nizu je važan, za razliku od mape, u kojoj redosled parova ključ/vrednost nije bitan i vrednosti se prepoznaju po ključevima.
- **array(value1, value2, ...)** : Vraća niz svih vrednosti prosleđenih kao parametri.
- **array_append(array, value)**: Vraća niz sa zadatom vrednošću dodatom na kraj.
- **array_cat(array1, array2, ...)**: Vraća niz nastao spajanjem svih zadatih nizova.
- **array_contains(array, value)**: Vraća tačno ako niz sadrži zadatu vrednost.
- **array_distinct(array)**: Vraća niz različitih vrednosti zadatog niza.
- **array_find(array, value)**: Vraća indeks vrednosti u nizu, od 0 za prvu, ili -1 ako nije pronađena.
- **array_first(array)**: Vraća prvu vrednost niza.
- **array_get(array, index)**: Vraća N-tu vrednost niza, od 0 za prvu.
- **array_insert(array, pos, value)**: Vraća niz sa vrednošću dodatom na zadati položaj.
- **array_intersect(array1, array2)**: Vraća tačno ako bilo koji element array1 postoji u array2.
- **array_last(array)**: Vraća poslednju vrednost niza.
- **array_length(array)**: Vraća broj elemenata niza.
- **array_prepend(array, value)**: Vraća niz sa vrednošću dodatom na početak.
- **array_remove_all(array, value)**: Vraća niz bez svih pojavljivanja zadate vrednosti.
- **array_remove_at(array, pos)**: Vraća niz bez elementa zadatog indeksa.
- **array_reverse(array)**: Vraća niz sa obrnutim redosledom vrednosti.
- **array_slice(array, start_pos, end_pos)**: Vraća deo niza određen argumentima start_pos i end_pos.
- **array_to_string(array, delimiter, empty_value)**: Spaja elemente niza u tekst razdvojen graničnikom, uz opcioni tekst za prazne vrednosti.
- **regexp_matches(string, regex, empty_value)**: Vraća niz svih tekstova uhvaćenih grupama regularnog izraza, u redosledu kojim se grupe pojavljuju u zadatom izrazu za tekst.
- **string_to_array(string, delimiter, empty_value)**: Deli tekst u niz pomoću graničnika i opcionog teksta za prazne vrednosti.

**Izrazi boja**
- **create_ramp(map, discrete)**: Vraća preliv iz mape tekstualnih boja i koraka.

**Izrazi datuma i vremena**
- **epoch(date)**: Vraća interval u milisekundama između Unix epohe i zadatog datuma.

**Opšti izrazi**
- **env(name)**: Dobija promenljivu okruženja i vraća njen sadržaj kao tekst, ili NULL ako ne postoji.
- **raster_statistic(layer, band, property)**: Vraća statistiku rasterskog sloja. Svojstva: min/max/avg/range/stdev/sum
- **with_variable(name, value, node)**: Postavlja promenljivu za izraz prosleđen kao treći argument. Korisno je za složene izraze u kojima se ista izračunata vrednost koristi na više mesta.

**Geometrijski izrazi**
- **extend(geometry, start_distance, end_distance)**: Produžava linijske nizove za zadate dužine na početku i kraju
- **hausdorff_distance(geometry a, geometry b, densify_fraction)**: Vraća Hausdorfovo rastojanje dve geometrije, meru njihove sličnosti. Manje rastojanje označava sličnije geometrije.
- **inclination(inclination(point_a, point_b)**: Vraća nagib od zenita (0) do nadira (180) od point_a do point_b.
- **make_circle(center, radius, segment)**: Izrađuje kružni segmentirani poligon.
- **make_ellipse(center, semi_major_axis, semi_minor_axis, azimuth, segment)**: Izrađuje elipsasti segmentirani poligon.
- **make_regular_polygon(center, radius, number_sides, circle)**: Izrađuje pravilan poligon.
- **make_triangle()**: pomoć još nedostaje
- **minimal_circle(geometry, segment)**: Vraća najmanji obuhvatni krug geometrije, odnosno najmanji krug koji obuhvata sve geometrije skupa.
- **offset_curve(geometry, distance, segments, join, miter_limit)**: Vraća geometriju bočnog pomeranja linijskog niza. Rastojanja su u prostornom referentnom sistemu geometrije.
- **oriented_bbox(geom)**: Vraća najmanji orijentisani granični pravougaonik ulazne geometrije.
- **pole_of_inaccessibility(geometry, tolerance)**: Računa približni pol nepristupačnosti površine, unutrašnju tačku najudaljeniju od granice. Koristi algoritam polylabel (Vladimir Agafonkin, 2016), iterativni postupak koji garantuje pravi pol u zadatoj toleranciji.
- **simplify(geometry, tolerance)**: Pojednostavljuje geometriju uklanjanjem čvorova prema pragu rastojanja, Daglas–Pekerovim algoritmom. Zadržava velika odstupanja i smanjuje broj temena skoro pravih segmenata.
- **simplify_vw(geometry, tolerance)**: Pojednostavljuje geometriju prema pragu površine, algoritmom Visvalingam–Vajat. Uklanja temena koja stvaraju male površine, poput uskih šiljaka i skoro pravih segmenata.
- **smooth(geometry, iterations, offset, min_length, max_angle)**: Uglađuje geometriju dodavanjem čvorova koji zaobljuju uglove.
- **single_sided_buffer(geometry, distance, segments, join, miter_limit)**: Vraća bafer samo jedne strane linijskog niza. Rastojanja su u prostornom referentnom sistemu geometrije.

**Svojstvo sloja**
- **crs_description** vraća opis CRS-a sloja.

**Izrazi mapa**

Ova grupa sadrži funkcije za izradu i obradu struktura mapa, odnosno rečnika, parova ključ/vrednost i asocijativnih nizova. Ključevima se dodeljuju vrednosti, a redosled parova nije bitan.
- **map(key1, value1, key2, value2, , ...)**: Vraća mapu svih ključeva i vrednosti prosleđenih u parovima.
- **map_akeys(map)**: Vraća sve ključeve mape kao niz.
- **map_avals(map)**: Vraća sve vrednosti mape kao niz.
- **map_concat(map1, map2, ...)**: Vraća mapu svih unosa zadatih mapa. Ako imaju isti ključ, uzima se vrednost druge mape.
- **map_delete(map, key)**: Vraća mapu bez zadatog ključa i njegove vrednosti.
- **map_exist(map, key)**: Vraća tačno ako ključ postoji u mapi.
- **map_get(map, key)**: Vraća vrednost mape za zadati ključ.
- **map_insert(map, key, value)**: Vraća mapu sa dodatim parom ključ/vrednost.

**Slojevi karte**

Nova grupa sa slojevima tekućeg projekta. Vraća njihove interne identifikatore, koje koriste mnoge druge funkcije koje upućuju na slojeve.

**Matematički izrazi**
- **inclination(point_a, point_b)**: Vraća nagib od zenita (0) do nadira (180) od point_a do point_b.

**Operatori**
- **\~:** Proverava podudaranje tekstualne vrednosti sa regularnim izrazom.

**Izrazi zapisa i atributa**

preimenovano iz „Zapis”
- **get_feature_by_id(layer, feature_id)**: Vraća objekat sloja prema identifikatoru.
- **is_selected(feature, layer)**: Vraća da li je objekat izabran. Bez parametara proverava tekući objekat.
- **num_selected(layer)**: Vraća broj izabranih objekata zadatog sloja, podrazumevano sloja nad kojim se izraz računa.
- **represent_value(value, fieldName)**: Vraća podešenu prikaznu vrednost polja. Zavisi od tipa vidžeta i često je korisno za vidžete mape vrednosti.
- **uuid()**: Generiše univerzalno jedinstveni identifikator (UUID) za svaki red metodom Qt QUuid::createUuid. Svaki ima 38 znakova.

**Relacije**

Nova grupa sa svim raspoloživim relacijama tabela projekta, korisna za funkcije relation_aggregate.

**Zastarelo**
- **\$scale**: stara promenljiva za tekuću razmeru karte, zamenjena sa **maps_scale**

**Izmene**
- Promena funkcije **substr()**
  - podrška za negativni početak, npr. substr(\'hello\',-2) vraća \'lo\'
  - podrška za negativnu dužinu, npr. substr(\'hello\',3,-1) vraća \'ll\'
  - dužina je sada opciona, podrazumevano do kraja teksta, npr. substr(\'hello world\',7) vraća \'world\'
- **strpos()** sada koristi jednostavnu pretragu teksta unutar teksta
- **regexp_match()** sada vraća položaj podudaranja regularnog izraza

Ovu mogućnost razvili su brojni programeri
### Mogućnost: Promenljiva \@parent u agregatnim funkcijama
Omogućava pristup atributima i geometriji nadređenog objekta unutar filtera funkcije aggregate. Tako se agregati mogu računati za svaki objekat.

    E.g. max "measurement" for each point_station per polygon_research_area.
    
Ili podrazumevana vrednost atributa pri digitalizaciji objekata:

`aggregate(layer:='countries', aggregate:='max', expression:=\"code\", filter:=intersects( $geometry, geometry(@parent) ) )`

![image64](images/entries/7666e6f1fd7a95ec3e099c27c6bf9ef6b145c956.jpeg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Matthias Kuhn (OPENGIS.ch)](https://opengis.ch)
### Mogućnost: Funkcija izraza item_variables u rasporedima
Dodata je funkcija item_variables za izraze u kontekstu rasporeda.

Prima jedan argument, ID stavke rasporeda, i vraća mapu naziva promenljivih i njihovih vrednosti. Tako oznaka može preuzimati svojstva druge stavke, na primer:

Umetanje razmere karte u oznaku:

`map_get( item_variables( 'map'),'map_scale')`

Umetanje x koordinate središta karte u oznaku:

`x(map_get( item_variables( 'map'),'map_extent_center'))`

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
## Документација
### Mogućnost: Unapređenja algoritama obrade
Algoritmi obrade pregledani su i dokumentovani. Dugme Pomoć otvara QGIS sajt sa unapređenim opisom i slikama algoritma.

![image65](images/entries/ca710bbcb3e67a83217d5894ccccfcb5103b1bf4.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je QGIS Grant Proposal

Ovu mogućnost razvili su [Matteo Ghetta (Faunalia), Alexander Bruy](http://www.faunalia.eu/)
## Симбологија
### Mogućnost: Vidljivost sloja simbola definisana podacima
Dodaje zamenu definisanu podacima za kontrolu vidljivosti sloja simbola. Omogućava isključivanje pojedinih slojeva simbola za odgovarajuće objekte.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Čuvanje i vraćanje preliva jednokanalnog pseudokolornog prikaza
Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Tačke i inči kao jedinice simbola
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi vidžet dugmeta preliva boja
QGIS 3.0 znatno unapređuje prelive novim vidžetom dugmeta: pamti prilagođene prelive pri ponovnom otvaranju projekta, omogućava obrtanje preliva širom QGIS-a, daje brz pristup omiljenim prelivima i prijatniji rad sa katalozima cpt-city i ColorBrewer.

![image73](images/entries/547ffa26f79435ff28198820bb0d95dc495b4f13.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Prerada i nadogradnja upravljanja stilovima
Upravljanje stilovima značajno je unapređeno:
- Novi sistem omiljenih grupa podrazumevani je prikaz liste simbola
- Izabrana oznaka ili pametna grupa liste simbola ostaje sačuvana pri promeni sloja i između sesija
- Lista simbola ažurira izbor oznaka i pametnih grupa pri dodavanju, preimenovanju i uklanjanju kategorija
- Pri čuvanju simbola u bazu stilova mogu se neposredno dodati oznake i status omiljenog
- Grupe su potpuno zamenjene oznakama radi jednostavnijeg upravljanja
- Oznake su uključene u interfejs uvoza i izvoza

![image74](images/entries/bb43cc8a048018b0f54463674ebf2d11bb0abc21.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Boja i providnost više stavki rasterskih iscrtavača
Boja i providnost sada se istovremeno menjaju za više vrednosti jednokanalnog pseudokolornog i paletnog iscrtavača. Izaberite vrednosti u listi i desnim klikom otvorite meni.

![image75](images/entries/dc60a3f5fdc3a6568e8f3b9bf635066fcde9926d.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Alfa klizač u padajućem meniju dugmeta boje
Brzo podešavanje alfa komponente boje

![image76](images/entries/669437f416c6ef5c18dd87ecdfc52772e0b597c7.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Radnje razvlačenja rastera podržavaju pseudokolorni iscrtavač
Ovu mogućnost razvio je Mathieu Pellerin
### Mogućnost: Providnost u paletnom iscrtavaču
U QGIS-u 3.0 providnost se može menjati za pojedinačne vrednosti paletnog iscrtavača.

![image77](images/entries/603b73fbf8ad7db9cdb43689641eb70326c11bbf.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Automatsko razvlačenje rastera pri osvežavanju prikaza
Videti <https://lists.osgeo.org/pipermail/qgis-developer/2016-September/044393.html>, nastavak automatske klasifikacije pseudokolornog rastera prema ažuriranom obuhvatu.

Ovu mogućnost razvio je Even Rouault
### Mogućnost: Margine sadržaja napomena
Omogućava zadavanje leve, gornje, desne i donje margine sadržaja napomene.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Stilizovanje napomena simbolima ispune
Okviri napomena sada koriste mehanizam simbolike QGIS-a, pa mogu koristiti sve postojeće stilove ispune.

Kao i efekte iscrtavanja i parametre simbola definisane podacima.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Iscrtavač grupa tačaka
Novi iscrtavač grupiše bliske tačke u jedan marker. Opcionom oznakom prikazuje broj objedinjenih objekata.

Unapređen je i iscrtavač sa pomeranjem tačaka:
- tačke se dodeljuju najbližoj grupi umesto prvoj u rasponu pretrage; ranije su ponekad pripadale udaljenijoj grupi, sa manje predvidljivim rasporedom
- pojedinačne tačke pravilno prikazuju sopstveno stanje izbora
- znatno uređen kod i dokumentacija.

Za programere: QgsPointDisplacementRenderer podeljen je tako da nova čisto virtuelna osnovna klasa QgsPointDistanceRenderer otkriva i grupiše tačke. Novi iscrtavač je koristi radi izbegavanja dupliranja koda.

Detalji su u [programu grupnog finansiranja](https://north-road.com/qgis-cluster-renderer-crowdfunding/).

![image78](images/entries/a9a26b2c7154f918f8b218c2e01f3b38f599436a.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su Andreas Neumann, Qtibia Engineering (Tudor Barascu), Karl-Magnus Jönsson, Geonesia (Nicolas Ponzo) i brojni drugi anonimni podržavaoci čije velikodušne priloge takođe veoma cenimo!

Ovu mogućnost razvio je [Nyall Dawson](https://north-road.com/qgis-cluster-renderer-crowdfunding/)
### Mogućnost: NOVI ALGORITMI BOJENJA KARATA U QGIS-U 3.0
Videti <http://nyalldawson.net/2017/02/new-map-coloring-algorithms-in-qgis-3-0/>

![image79](images/entries/1a507363f0c35065d8c2751e167531b96600d700.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Nyall Dawson
### Mogućnost: Novi preliv unapred izabranih boja
Omogućava preliv od liste izabranih boja. Ranije nije bilo klasifikacije iscrtavača prema ranije izabranoj listi, već su boje morale ručno da se menjaju, što je nepraktično za čestu upotrebu iste šeme. Slično je ColorBrewer opcijama, ali korisnik bira sopstvenu listu, jer Cynthia Brewer nije jedini stručnjak za kartografske boje!

![image80](images/entries/ea1e2fe7215ea888b9de00329e230f6b665610a6.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Privremeno isključivanje slojeva simbola
Novo polje na dnu svojstava sloja simbola kontroliše njegovu uključenost. Isključeni slojevi se ne crtaju, ali se čuvaju i mogu ponovo uključiti. Time se izgled lakše podešava bez brisanja sloja simbola.

![image81](images/entries/555204a38e13852e4717179a9981cb522244613a.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Jednostavno stilizovanje diskretnih rastera
U QGIS-u 3.0 paletni iscrtavač prilagođen je diskretnim rasterima, poput zemljišnog pokrivača i logičkih rastera. Preimenovan je u „Paleta/jedinstvene vrednosti”; dugme „Dodaj jedinstvene vrednosti” učitava sve različite vrednosti i automatski im dodeljuje boje iz preliva.

Jedinstvene vrednosti računaju se u pozadinskoj niti radi odziva pri velikim i udaljenim rasterima. Mogu se ručno dodavati klase i menjati vrednost piksela postojećih. Podržano je grupno brisanje i istovremena promena boje, providnosti i oznaka.

Palete se učitavaju iz tekstualnih datoteka formata ESRI clr, GDAL i GRASS tabela boja i mogu se sačuvati u clr tekst radi deljenja.

![image82](images/entries/536a7bce4d526e2d5fbeeb3189de6f60b2d79256.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su Stéphane Henriod, Satelligence (<http://satelligence.com/>), Bird\'s Eye View (<https://www.birdseyeviewgis.com/>), drugi anonimni podržavaoci

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Postavljanje oznaka
### Mogućnost: Veličina fonta oznaka u milimetrima i pikselima
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Traka prilagođavanja oznaka uvek je uključena
Zahvaljujući **pomoćnom skladištu podataka** i uredivoj spojenoj tabeli ručno prilagođavanje oznaka uvek je dostupno. Posebna polja za položaj, rotaciju i druga svojstva više nisu potrebna za uključivanje trake. **Bez kopiranja izvora samo za čitanje, uz mnogo brže oznake!** **Pažnja:** oznake se **čuvaju samo uz projekat**, u .qgd SQLite bazi ili unutar .qgz arhiviranog projekta. Pri deljenju projekta podelite i .qgd datoteku.

Iskusni korisnici i dalje mogu koristiti polja izvora definisana podacima. Zadajte ih u svojstvima sloja kao ranije!

![image83](images/entries/546a77b230bf9b0b28bf61bb231b78cbb6bd5b5f.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansiralo je [francusko Ministarstvo ekologije i održivog razvoja](https://www.ecologique-solidaire.gouv.fr/)

Ovu mogućnost razvio je [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
## Дијаграми
### Mogućnost: Svojstva definisana podacima
Više svojstava dijagrama može se definisati podacima:
- Dužina
- Приоритет
- ZIndex
- IsObstacle
- Прикажи
- AlwaysShow
- Početni ugao dijagrama

Razvoj ove mogućnosti finansirao je QGIS Grant Program

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
## Приказивање
### Mogućnost: Podrška za dinamičke slojeve
QGIS 3.0 podržava slojeve koji se automatski ponovo iscrtavaju u zadatom intervalu, bez treperenja. Korisni su za stalno promenljive podatke, poput voznog parka ili jata ptica sa telemetrijskim podacima.

![image84](images/entries/5a9cd3df6f804b903fee30a08f7018887c1d8710.gif)

Ovu mogućnost razvili su Kartoza & North Road
### Mogućnost: Osvežavanje sloja i radnje prema PostgreSQL NOTIFY signalu
Pored dinamičkih slojeva, radnje ili osvežavanje mogu se pokrenuti samo kada baza pošalje obaveštenje QGIS-u. Troši manje resursa od periodičnog osvežavanja, a omogućava čak i aplikaciju za ćaskanje u QGIS-u :)

Videti <https://vimeo.com/236604742>

<http://oslandia.com/en/2017/10/07/refresh-your-maps-from-postgresql/>

Razvoj ove mogućnosti finansirao je [QGIS.org Grant application](https://qgis.org)

Ovu mogućnost razvio je [OSLANDIA - Vincent Mora](https://github.com/vmora)
### Mogućnost: Keširanje oznaka radi izbegavanja nepotrebnog ponovnog iscrtavanja
Posle iscrtavanja karte rezultat oznaka kešira se kao slika. Ako je moguće ponovo koristiti, ne moraju se ponovo iscrtavati svi slojevi uključeni u postavljanje oznaka niti rešavati njihov raspored. Zato su **osvežavanja posle promena slojeva BEZ OZNAKA mnogo brža**. Promene slojeva sa oznakama i dalje zahtevaju potpuno ponovno iscrtavanje svih označenih slojeva.

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Mrežasti iscrtavač pomeranja tačaka
Mrežasti iscrtavač pomeranja tačaka

![image85](images/entries/0247dfa555b6a80139f399b69071a2cc9bd278b3.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Muhammad Yarjuna Rohmat (Kartoza)](http://www.kartoza.com)
## Digitalizacija
### Mogućnost: Izbor raspona temena alatkom za čvorove
Omogućava izbor **raspona temena** jednog objekta.

Uključuje se kombinacijom **Shift+R**. Zatim kliknite početnu i krajnju tačku objekta da izaberete sva temena između njih.

Izbor raspona može se uvek otkazati desnim klikom ili tasterom Esc.

Za zatvorene krive, odnosno poligone, držanje **Ctrl** pri izboru krajnje tačke bira duži put oko prstena.

![image86](images/entries/b44524fe2864249a334cb7d21fd1a0c1d885ff15.gif)

Razvoj ove mogućnosti finansiralo je [francusko Ministarstvo nadležno za ekologiju](https://www.ecologique-solidaire.gouv.fr/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](http://www.lutraconsulting.co.uk)
### Mogućnost: Podrazumevana Z vrednost
Izrada GeoPackage i shapefile datoteka sada podržava Z vrednosti

![image87](images/entries/80e8c78a1b38dfde5120144fac7354e800b9daff.png.400x300_q85_crop.webp)

Ovu mogućnost razvili su Alexander Lisovenko / Paul Blottiere
### Mogućnost: Pomeranje objekta uz naprednu digitalizaciju
Pomerite objekat novim postupkom klik–klik i koristite panel i prečice napredne digitalizacije za ograničavanje uglova, rastojanja i tačnih XY koordinata.

Ovu mogućnost razvio je Denis Rouzaud
### Mogućnost: Kopiranje i pomeranje objekta u alatki za pomeranje
Omogućava da izabrani objekat duplirate i pomerite jednim potezom

![image88](images/entries/eea327329365ad80c7fc3363ad0fb455fc9d4335.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Denis Rouzaud
### Mogućnost: Praćenje sa pomerajem
Alatka digitalizacije praćenjem sada podržava pomeraj, kao na pratećoj slici.

![image89](images/entries/974604dc8908668c2d727e12975707560cffb493.gif)

Razvoj ove mogućnosti finansirao je [d.b.g. Datenbankgesellschaft mbH](http://www.datenbankgesellschaft.de/)

Ovu mogućnost razvio je [Martin Dobias](http://www.lutraconsulting.co.uk)
### Mogućnost: Prerada alatke za temena
Alatka za čvorove preimenovana je u alatku za temena i potpuno prerađena radi veće prilagodljivosti. Važnije promene su:
1. Umesto obaveznog prethodnog izbora jednog objekta, sada radi sa više objekata istovremeno. Lako se biraju temena više objekata i zajedno pomeraju ili brišu. Za ograničavanje na određene objekte prvo ih izaberite alatkom izbora; tada se obrađuju samo njihova temena.
2. Umesto samo tekućeg sloja, sada radi sa svim slojevima u režimu uređivanja. Mnogo je lakše pomerati povezane objekte iz različitih slojeva. Tekući sloj i dalje ima prednost kada postoji više mogućih temena.
3. Objekti i njihova temena ističu se pri prelasku pokazivača, radi boljeg vizuelnog odziva.
4. U QGIS-u 2.x temena su se pomerala klikom, prevlačenjem sa pritisnutim dugmetom i otpuštanjem. Sada se koristi klik–klik: klikom se teme uzme, pomera bez držanja dugmeta i ponovnim klikom spusti. Razlozi su:
5. lakše precizno postavljanje bez stalnog pritiskanja dugmeta
6. nema nenamernog pomeranja čvorova
7. operacija se može otkazati
8. karta se može pomerati razmaknicom dok se čvor pomera

Više informacija nalazi se na <https://github.com/qgis/QGIS-Enhancement-Proposals/issues/69>.

![image90](images/entries/c2761555d13be6b8a1893da2bd3240dd6343c9a6.gif)

Razvoj ove mogućnosti finansirao je [QWAT](http://qwat.org/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Srednji markeri za dodavanje temena
Alatka sada prikazuje dodatne markere na sredini segmenata. Klikom se dodaje novo teme. Postojeći postupak dvostrukog klika na segment ostaje dostupan.

![image91](images/entries/b47f105d5ea3ecf5176a8296cc386c65bce21da7.gif)

Razvoj ove mogućnosti finansirao je [QWAT](http://qwat.org/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Alatka za temena: nastavljanje linije
Pri uređivanju linijskih nizova prelazak mišem ka prvom ili poslednjem temenu prikazuje dodatni marker uz kraj. Klik dodaje teme na kraj geometrije.

![image92](images/entries/b355e0701d6b395d25a965cc7d31b9f8acce49d7.gif)

Razvoj ove mogućnosti finansirao je [QWAT](http://qwat.org/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
### Mogućnost: Alatka za temena: napredna digitalizacija
Panel napredne digitalizacije sada radi i sa alatkom za temena. Koordinate novih ili postojećih temena unose se kao u drugim alatkama digitalizacije.

![image93](images/entries/297f18356a626066332b4c28e13ce4c94bb70166.gif)

Razvoj ove mogućnosti finansirao je [QWAT](http://qwat.org/)

Ovu mogućnost razvio je [Martin Dobias (Lutra Consulting)](https://www.lutraconsulting.co.uk/)
## Upravljanje podacima
### Mogućnost: Pomeranje prikaza na tekući objekat tabele atributa
![image94](images/entries/2f488f086cb64fb0394d1848b4a41f28f80a2adf.gif)

Ovu mogućnost razvio je Marco Hugentobler
### Mogućnost: Karta obuhvata CRS-a u svojstvima projekta
![image95](images/entries/d56d5d68aff5b7f10999751041490769b79e619d.png.400x300_q85_crop.webp)
### Mogućnost: Podrška za pomoćno skladište
Nova kartica svojstava vektorskog sloja upravlja pomoćnim skladištem:

Nova radnja *Sačuvaj podatke u projektu* u meniju definisanja podacima olakšava upravljanje pomoćnim podacima svojstva:

Pomoćni podaci čuvaju se u SQLite bazi kojom upravlja OGR dobavljač umesto Spatialite-a, radi što manje datoteke. Baza sa ekstenzijom *.qgd* čuva se uz projekat ili neposredno unutar novog *.qgz* formata.

Pogledajte izvorni [zahtev za izmenu](https://github.com/qgis/QGIS/pull/5086) i članak sa [dodatnim objašnjenjima](http://oslandia.com/en/2017/10/17/auxiliary-storage-support-in-qgis-3/)

![image96](images/entries/f0fded6f5276d4b7e51b11834bad3d615e2b4f2d.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Paul Blottiere / Oslandia](http://oslandia.com/)
### Mogućnost: Prerada metapodataka
U QGIS-u 3.0 uvedena je interna formalizovana šema metapodataka, odvojena od formata projekta, i novi API za čitanje i pisanje metapodataka slojeva. Prikaz je odvojen od uređivanja, uz novu alatku za uređivanje. Metapodaci se čuvaju u projektu, a mogu i kao XML uz datotečne slojeve ili u lokalnoj SQLite bazi za udaljene slojeve poput PostGIS-a.

Odluke o dizajnu opisane su u predlogu unapređenja [QEP-92](https://github.com/qgis/QGIS-Enhancement-Proposals/issues/91)

Ovo je prva faza razvoja potpune infrastrukture metapodataka usklađene sa standardima. Tražimo dodatno finansiranje za potpuniju realizaciju; budući radni paketi opisani su u [ovom dokumentu](https://docs.google.com/document/d/1twE8J345Sz1rk1z34672eqlEiL2mJT4bZbuF5oRTCoM/edit?usp=sharing).

Specifikacija QGIS šeme metapodataka nalazi se [ovde](https://github.com/qgis/QGIS/blob/master/resources/qgis-resource-metadata.xsd).

Glavni finansijer bila je [Svetska banka/GFDRR](https://www.gfdrr.org), uz podršku [NINA](https://www.nina.no/english).

![image97](images/entries/a26adc99ea62733e65222769095537e3be3fb29a.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [WorldBank/GFDRR](http://gfdrr.org)

Ovu mogućnost razvili su [Kartoza i saradnici](http://kartoza.com)
### Mogućnost: Objedinjeni dijalog upravljača izvorima podataka
Jedinstveni dijalog za upravljanje izvorima i učitavanje slojeva.

![image98](images/entries/3d6a40ee709ca4f18d8532291f3cbc97997f1932.gif)

Razvoj ove mogućnosti finansirao je Boundless

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: Uklanjanje alatke OSM Downloader
Uklonjena je alatka za preuzimanje OSM podataka iz QGIS-a 2.x. Preporučujemo dodatak QuickOSM, prenet na QGIS 3.0.
## Obrasci i vidžeti
### Mogućnost: Kontrola oznaka pojedinačnih vidžeta za uređivanje
U uređivaču sa prevlačenjem dvostruki klik na stavku određuje da li se njena oznaka prikazuje.

Ovu mogućnost razvio je Matthias Kuhn
### Mogućnost: Podesiva dugmad povezivanja objekata u uređivaču relacija
Ovu mogućnost razvio je Matthias Kuhn
### Mogućnost: Uslovna vidljivost kartica i grupnih okvira
Nova opcija uslovno prikazuje ili skriva kartice i grupe obrazaca sa prevlačenjem. Podešava se dvostrukim klikom u stablu uređivača polja. Izraz vidljivosti ponovo se računa pri svakoj promeni vrednosti i odgovarajuće prikazuje ili skriva element.

Ovu mogućnost razvio je Matthias Kuhn
### Mogućnost: Pametniji podrazumevani vidžeti i dodaci za njihov izbor
Vidžeti sada ocenjuju koliko dobro obrađuju tip polja, pa se bira bolji podrazumevani vidžet.

Dodaci mogu birati tip prema spoljnim informacijama. Jedan koristi PostgreSQL tabelu za zadavanje tipa i podešavanja vidžeta svakog polja.

Automatski izbor RelationReference vidžeta za strane ključeve.

Ovu mogućnost razvio je Patrick Valsecchi
### Mogućnost: Obavezna i neobavezna ograničenja polja
Neobavezna ograničenja samo upozoravaju, bez sprečavanja čuvanja objekta. Obavezna blokiraju čuvanje neusaglašenih objekata. Ograničenja koja prepozna dobavljač uvek su obavezna.

![image99](images/entries/da468dc209eb7e7da3696ee26850af6b9017312c.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je OpenGIS.ch

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Radnje na nivou sloja
Novo dugme tabele atributa pokreće radnje koje se odnose na ceo sloj umesto pojedinačnih objekata. Obično rade sa svim objektima ili izborom.

Ovu mogućnost razvio je Matthias Kuhn
### Mogućnost: Vrednosti polja u automatskom dopunjavanju filtera obrasca
Automatsko dopunjavanje ažurira se u pozadini, pa interfejs ostaje odzivan i kada povezana tabela ima milione zapisa.

Sada služi za pretragu tekstualnih polja, pa je vidljivo u pregledaču kada filtrirate tekstualno polje ili u izboru/filteru obrasca koji otvarate izborom sloja i pritiskom na F3.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Prečice zumiranja i treptanja objekata u izboru pomoću obrasca
Omogućava veoma brzo pronalaženje i prepoznavanje objekata koji odgovaraju uslovima obrasca

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Između i nije između za numerička polja izbora obrascem
![image100](images/entries/4bfb34794edbff35e6336c165993278e9a515644.jpeg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
## Легенда слоја
### Mogućnost: Radnja za skrivanje neizabranih slojeva
Brzo skriva sve neizabrane slojeve, što je praktično u velikim projektima kada želite zadržati samo nekoliko slojeva

![image101](images/entries/a8419d6027de9351afa6f8a99700509b24cc7418.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [SMEC (Surbana Jurong)](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Promenjeno ponašanje vidljivosti slojeva u grupama
- Uključivanje i isključivanje grupe ne menja stanje podređenih stavki. Čvor je vidljiv samo ako su uključeni i on i svi njegovi nadređeni.
- Grupe više nemaju poluuključeno stanje
- **Ctrl-klik** na isključenu grupu uključuje nju i sve njene potomke.
- Klik na isključen sloj uključuje njega i sve njegove nadređene.
- Ctrl-klik na uključenu grupu isključuje nju i sve potomke.
- Ctrl-klik na uključen sloj isključuje njega i sve nadređene.
- Radnje su dostupne u kontekstnom meniju stabla.
- Slojevi nevidljivi zato što su oni ili nadređeni isključeni prikazuju se sivo.

Ovu mogućnost razvio je Even Rouault
## Uređivač rasporeda karte
### Mogućnost: Odvojena kontrola horizontalnih i vertikalnih linija tabela rasporeda
Horizontalne i vertikalne linije tabele sada se nezavisno kontrolišu, što proširuje mogućnosti stilizovanja direktno u QGIS-u.

![image102](images/entries/ac1b2079c9e6c19747322d246d666df7e3c4ac0d.jpg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Prevlačenje QPT-a u QGIS za novi raspored iz šablona
Razvoj ove mogućnosti finansirao je [SMEC (Surbana Jurong)](http://www.smec.com/en_au)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Prilagođeni razmak redova oznaka legende rasporeda
Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Izbor CRS-a stavki karte
CRS stavke karte može se razlikovati od projekta i glavnog prikaza. Različite stavke mogu imati različite CRS-ove, na primer pregledna i glavna karta.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Shift ograničava uglove pri crtanju polilinija i poligona
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Više kontrola definisanih podacima
Boje **okvira** i **pozadine** stavke; **SVG boje i širina konture slike rasporeda**, naročito korisno za strelicu severa; **naslovi legende i broj kolona**; **boje i širina linije razmernika**.

Razvoj ove mogućnosti finansirao je QGIS Grant Program

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Prerada uređivača rasporeda karte
Temeljna prerada upravljanja rasporedima u kodu QGIS-a.

Glavne novine:
- Nova klasa QgsLayoutManager čuva, serijalizuje i deserijalizuje rasporede i pridružena je QgsProject-u. Osnovni kod tako pristupa rasporedima projekta. Sve upravljanje premešteno je iz aplikacije u jezgro, pa server i druga rešenja, poput QField-a ili roam-a, mogu pristupati rasporedima bez nepouzdanog XML raščlanjivanja.
- Prozori rasporeda izrađuju se na zahtev i uništavaju pri zatvaranju. Više se pri učitavanju ne izrađuju svi prozori i vidžeti svake stavke. **To je ranije bio glavni razlog sporog učitavanja projekata sa rasporedima**. I vidžeti svojstava stavki nastaju tek kada se stavka izabere.
- Uništavanje prozora uklanja i **Qt grešku** koja je blokirala plutajuće panele rasporeda. Paneli stavke, rasporeda i drugi sada mogu plutati, što je mnogo pogodnije za rad preko celog ekrana sa više monitora.
- **Prerađen API za rad sa rasporedima preko iface**. Pošto prozori postoje samo dok su otvoreni, sve iface metode jasno važe samo za njih. Dodat je i jednostavan stabilan interfejs za dodatke i skripte. Za sada je osnovni, ali se ubuduće može proširivati za dodatnu interakciju.
- Mnogo uređivanja i uklanjanja koda

Više informacija na <https://north-road.com/qgis-layout-and-reporting-engine-campaign/>

![image103](images/entries/fa298be4fea348f58b9bd2f4bea30f2e7f1c2ee5.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirali su švajcarska grupa korisnika QGIS-a i mnogi drugi!

Ovu mogućnost razvio je [Nyall Dawson (North Road)](http://north-road.com)
## Alatke za analizu
### Mogućnost: Brojanje jedinstvenih rasterskih vrednosti u obradi
<http://imhere-asia.com/blog/post/qgis-raster-layer-unique-values-count>

Ovu mogućnost razvio je <http://imhere-asia.com/>
## Обрада
### Mogućnost: Novi algoritam pomeranja linija
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi algoritam jednostranih bafera
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Izbor metode pojednostavljivanja
Korisnici sada biraju metodu algoritma pojednostavljivanja geometrija: postojeći Daglas–Pekerov algoritam prema rastojanju, Visvalingamov prema površini ili prijanjanje na mrežu.

Visvalingamov algoritam obično daje kartografski lepši rezultat od standardnih metoda prema rastojanju.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Tipovi izlaznih geometrija u modelima
Ulazi podređenih algoritama modela filtriraju se tako da uključuju samo one koji generišu odgovarajuće tipove geometrija za drugi algoritam

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Ugaoni prag algoritma uglađivanja
QgsGeometry::smooth dobio je opciju da ne uglađuje segmente kraće od praga ili oštre uglove koji prelaze zadati prag

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Bolja podrška za Z/M dimenzije i zakrivljene geometrije
Mnogo više algoritama čuva Z/M podatke, a mnogi pravilno zadržavaju i zakrivljene geometrije bez prinudne segmentacije.
### Mogućnost: Rasterska analiza u Obradi
Iz dodatka Raster Analysis u Obradu preneti su sledeći algoritmi:
- Аспект
- Пад
- Рашчлањеност терена
- Сенчење
- Рељеф

Sada se mogu koristiti u skriptama, modelima i grupnoj obradi.

![image104](images/entries/f5980f4840b9c822e5a228ec03da59168cd9c5e9.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Novi algoritam izdvajanja određenih čvorova
Izdvaja zadate čvorove iz geometrija, na primer prvi ili poslednji.

Prihvata listu indeksa razdvojenih zarezima: 0 je prvi čvor, 1 drugi i tako dalje. Negativni indeksi broje od kraja: -1 je poslednji, -2 pretposlednji.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Zonska statistika iz dodatka dostupna u panelu alatki
Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Algoritam izvršavanja Spatialite SQL-a
Ovu mogućnost razvio je Mathieu Pellerin
### Mogućnost: Novi algoritam produžavanja linija
Produžava linijske nizove za zadato rastojanje na početku i kraju

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi algoritam izdvajanja izrazom
Filtrira ulazni sloj izrazom

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Algoritam uvoza u Spatialite
Ovu mogućnost razvio je Mathieu Pellerin
### Mogućnost: Algoritmi interpolacije
IDW i TIN interpolacija iz dodatka dostupne su u panelu alatki

Zato je dodatak Interpolation uklonjen

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Novi algoritam izračunavanja geometrije izrazom
Ažurira postojeće ili izrađuje nove geometrije ulaznih objekata pomoću QGIS izraza. Time su omogućene složene izmene uz punu prilagodljivost mehanizma izraza za obradu i izradu izlaznih geometrija.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Algoritam prijanjanja geometrija na sloj
Prenos dodatka Geometry Snapper u Obradu

Algoritam podržava prijanjanje na druge tipove slojeva, uključujući tačkaste i linijske

Algoritam prihvata parametar režima sa novom opcijom prednosti najbliže tačke geometrije. Ranije su čvorovi imali prednost čak i kada su bili udaljeniji od segmenta. Sada se može prijanjati na najbližu tačku, bez obzira da li je čvor ili segment.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi tip ulaza za izraze
Ulazi izraza mogu se povezati sa nadređenim slojem kako bi uređivač prikazivao prava polja i promenljive sloja.

Namenjen je algoritmima koji izričito zahtevaju izraz, poput izbora i izdvajanja izrazom.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: SplitWithLines
Preimenovanje SplitLinesWithLines u SplitWithLines; prihvatanje i poligonskog ulaza; korišćenje samo izabranih linija ako Obrada koristi izbor; poruka dnevnika pri deljenju višedelnih geometrija; ažuriranje pomoći

Ovu mogućnost razvio je Bernhard Ströbl
### Mogućnost: Algoritam pola nepristupačnosti
Algoritam obrade računa pol nepristupačnosti površine, unutrašnju tačku najudaljeniju od njene granice. Koristi polylabel (Vladimir Agafonkin, 2016), iterativni algoritam koji garantuje pravi pol unutar zadate tolerancije. Preciznija tolerancija zahteva više iteracija i duži proračun.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Izdvajanje atributom za NULL i ne-NULL vrednosti
Podržava filtriranje prema tome da li je vrednost atributa NULL ili nije NULL

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Algoritam izrade indeksa atributa
Izrađuje indeks atributa sloja za brže filtriranje

Podrška zavisi od osnovnog dobavljača podataka

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi algoritam uklanjanja geometrija
Uklanja sve geometrije ulaznog sloja i vraća objekte samo sa atributima

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Univerzalni algoritam osnovne statistike polja
Zamenjuje odvojene osnovne statistike numeričkih i tekstualnih polja i dodaje datumska, vremenska i datumsko-vremenska polja.

Jedinstveni algoritam omogućava prilagodljivije modele kada tip polja nije unapred poznat.

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Dodatak toplotne karte prenet u algoritam obrade
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi algoritam ortogonalizacije geometrija
Pokušava da pretvori uglove geometrija u prave uglove ili prave linije

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Algoritmi mrežne analize
Najkraći put i područje usluge dodati u Obradu

Najkraći put računa se i od tačke do svih tačaka sloja ili od svih tačaka do krajnje tačke. Mogu se izraditi i područja usluge za sve tačke sloja.

Zato je dodatak Roadgraph uklonjen.

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Izvoz modela obrade u PDF/SVG
Pored bitmap slika, modeli se sada izvoze u PDF i SVG nezavisne od rezolucije. To omogućava kvalitetan prikaz modela za ugrađivanje u naučne radove i knjige.

![image105](images/entries/0ad81df99f01b91d2421263ad35fdc4430c483e0.jpg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Novi algoritam pražnjenja tabela
Nepovratno briše sve objekte tabele\... koristite oprezno!

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Opcija postupanja sa neispravnim objektima
Ovu mogućnost razvio je Victor Olaya
### Mogućnost: Ispravka neispravnih geometrija ugrađenom realizacijom makeValid()
Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Pretraga u dijalogu preuzimanja skripti i modela
Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Opšti algoritam centroida
Prerađen algoritam centroida obrađuje i nepoligonske slojeve

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Unapređeno izdvajanje čvorova
Algoritam sada čuva indeks čvora, rastojanje duž linije i ugao čvora

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Novi algoritam pomeranja tačaka
Omogućava pomeranje geometrija za zadate x/y pomeraje

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Unapređen prozor modelara obrade
Prozor modelara dobio je više unapređenja: kontrole zumiranja na traci alatki, podesive položaje panela ulaza i algoritama i mogućnost plutajućih panela iznad prozora obrade.

![image106](images/entries/d7d74d9113516f51289380755f1862324c83feb5.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Novi izveštaj jedinstvenih rasterskih vrednosti
Novi algoritam obrade vraća broj pojavljivanja i površinu za svaku jedinstvenu vrednost zadatog rasterskog sloja.

![image107](images/entries/096af77b050265c85d7ee203c2ab4d974b8be126.jpg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Mathieu Pellerin](http://www.imhere-asia.com/)
### Mogućnost: Uklanjanje TauDEM dobavljača iz osnovne Obrade
TauDEM dobavljač uklonjen je iz Obrade.

![image108](images/entries/c48a25965a147b866502d10771bea3e831a4d28e.jpeg.400x300_q85_crop.webp)
### Mogućnost: Preuzimanje datoteke kroz Obradu
Preuzimanje datoteke iz Obrade i upit udaljenom API-ju radi dobijanja GeoJSON-a

Ovu mogućnost razvio je [Etienne Trimaille](https://github.com/Gustry)
### Mogućnost: Optimizovan algoritam tačaka duž geometrije
Podržava i poligonske geometrije i NULL geometrije, a uz rastojanje svake tačke beleži i izvorni ugao linije.

![image109](images/entries/9b24dc337e4896a8be9b0e651e32b3dc9cb11593.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je Andreas Neumann

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Algoritam sortiranja prema izrazu
Razvoj ove mogućnosti finansirao je [DFAT/DMI](http://dfat.gov.au/pages/default.aspx)

Ovu mogućnost razvio je [Etienne Trimaille (Kartoza)](http://www.kartoza.com)
## Opcije aplikacije i projekta
### Mogućnost: Novi arhivirani format projekta .qgz
Na listi programera dugo je razmatran kontejner za XML projekat i druge resurse. Sada je dostupan, mada opciono. Pomoćno skladište koristi ga za pridruženu .qgd SQLite bazu. Nadamo se da će buduće verzije podržati ugrađivanje SVG-a, preliva boja, izvora, slika i drugih resursa\...

![image110](images/entries/b954811defffce51a7375ae24c640e0d1dcf88da.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansiralo je [francusko Ministarstvo ekologije i održivog razvoja](https://www.ecologique-solidaire.gouv.fr/)

Ovu mogućnost razvio je [OSLANDIA - Paul Blottiere](https://github.com/pblottiere)
### Mogućnost: Korisnički profili
Podešavanja i dodaci učitavaju se iz lokacije aplikacionih podataka platforme umesto .qgis3/2. Svaki profil ima odvojena podešavanja i dodatke.

To omogućava različita radna okruženja za testiranje, produkciju, demonstracije i drugo

Meni profila omogućava prebacivanje i izradu novih.

![image111](images/entries/82d90b2a02b84584279b5e2b75774631a0cd4a44.jpeg.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Nathan Woodrow](https://github.com/NathanW2)
## Претраживач
### Mogućnost: Prevlačenje slojeva iz stabla u panel pregledača
Olakšava, na primer, čuvanje privremenih slojeva u PostGIS-u

Ovu mogućnost razvio je Martin Dobias
### Mogućnost: Uklanjanje samostalne aplikacije QGIS Browser
Samostalni pregledač iz QGIS-a 2.x uklonjen je zbog slabe upotrebe i opterećenja održavanjem koje ne želimo nastaviti u kodu 3.0.
## Dobavljači podataka
### Mogućnost: Novi objedinjeni dijalog dodavanja sloja
Jednim dijalogom sada dodajete veliki broj formata podataka u QGIS.

![image114](images/entries/d81a5fba0df198b53ef60293ade556125499e5e8.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je [Alessandro Pasotti](https://www.itopen.it)
### Mogućnost: GeoPackage
- obrada podrazumevano koristi pkg
- čuvanje kao podrazumevano koristi pkg
- izrada novog sloja podrazumevano koristi pkg
- uvoz slojeva prevlačenjem u pregledaču

Ovu mogućnost razvio je Alessandro Pasotti
### Mogućnost: Svi GDAL rasterski formati za upis u dijalogu čuvanja rastera
Ovu mogućnost razvio je Nyall Dawson
### Mogućnost: Z/M geometrije u gpkg, Spatialite i memorijskom dobavljaču
Dobavljači gpkg, Spatialite i memorijskih slojeva sada podržavaju Z dimenziju i M vrednosti. Njihovo dodavanje dostupno je i u dijalozima izrade novog sloja.

![image115](images/entries/63c518b689c749b106944c9d48826abba90887f0.jpg.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [QWAT group, http://www.imhere-asia.com/](http://www.qwat.org)

Ovu mogućnost razvili su Mathieu Pellerin, Alexander Bury, Paul Blottiere
### Mogućnost: Ograničenja jedinstvenosti i ne-NULL vrednosti
Automatsko prepoznavanje ograničenja dobavljača realizovano je za Postgres, Spatialite i OGR

Klijentska ograničenja jedinstvenosti i ne-NULL vrednosti podešavaju se u QGIS-u.

Jedinstvenost je obavezna u obrascu atributa

Razvoj ove mogućnosti finansirao je OpenGIS.ch

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Integracija GeoNode-a
[GeoNode](http://geonode.org) je sistem upravljanja prostornim sadržajem otvorenog koda za jednostavno objavljivanje na vebu. QGIS 3.0 omogućava dodavanje GeoNode instance u stablo pregledača i učitavanje njenih slojeva kao WMS, WFS ili XYZ, bez traženja krajnjih adresa servisa. Kod WMS i XYZ pločica koristi se objavljeni GeoNode stil.

Ako GeoNode koristi QGIS Server umesto GeoServer-a, stilove možete kopirati sa servera na lokalni sloj, pa WFS izgleda isto kao na serveru, kao u priloženoj GIF animaciji.

Dostupne su i Python veze za dodavanje GeoServer slojeva iz dodataka. Za sopstveni GeoNode sa QGIS serverom pogledajte [ovu stranicu](https://github.com/kartoza/kartoza-rancher-catalogue/blob/master/README.md) sa uputstvom za Docker i Rancher.

![image116](images/entries/8f23a63a25a4ad14c8a35ccf52029aa8f8c96379.gif)

Razvoj ove mogućnosti finansirao je [WorldBank/GFDRR](https://www.gfdrr.org)

Ovu mogućnost razvio je [Kartoza](http://kartoza.com)
### Mogućnost: Prepoznavanje doslovnih podrazumevanih vrednosti Spatialite dobavljača
Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Indeks atributa za Spatialite dobavljača
Omogućava izradu indeksa atributa Spatialite slojeva

Razvoj ove mogućnosti finansirao je [North Road](https://north-road.com/)

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: Podrška za nizove
Podržavaju Postgres i Spatialite

Ovu mogućnost razvio je Patrick Valsecchi
### Mogućnost: HStore u PostGIS dobavljaču
### Mogućnost: Automatsko otkrivanje PostgreSQL relacija
Ovu mogućnost razvio je Patrick Valsecchi
### Mogućnost: Zavisnosti podataka između slojeva
Omogućava deklarisanje zavisnosti podataka između slojeva. Zavisnost postoji kada promena podataka jednog sloja, bez neposrednog korisničkog uređivanja, menja druge slojeve; na primer, kada okidač baze ažurira geometriju posle promene geometrije drugog sloja.

Ovu mogućnost razvio je Hugo Mercier
### Mogućnost: Reprojekcija pri DXF izvozu
Ovu mogućnost razvio je Juergen E. Fischer
### Mogućnost: Učitavanje i čuvanje stilova u GPKG i Spatialite bazi
Ovu mogućnost razvio je Even Rouault
### Mogućnost: Bolji rad sa podrazumevanim vrednostima
Bolji rad sa podrazumevanim klauzulama dobavljača, doslovnim vrednostima i QGIS izrazima i automatska obrada ograničenja jedinstvenih vrednosti u slojevima

Polja sa ograničenjem jedinstvenosti garantovano dobijaju jedinstvenu vrednost.

Zato se posle određenih radnji, poput kopiranja, lepljenja i podele objekata, atributi postavljaju na podrazumevanu vrednost kada je primenljivo.

Razvoj ove mogućnosti finansirali su kanton Cug i projekat QGEP

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
## QGIS Server
### Mogućnost: Prerada QGIS Server-a
QGIS prelazi na novu glavnu verziju! To je bilo neophodno zbog Python-a 3 i Qt5, ali i potrebnih nekompatibilnih API promena (<http://blog.qgis.org/2016/02/10/qgis-3-0-plans/>).

Pre godinu dana mali trol iz Švajcarske ukazao je koliko pažnje zahteva serverski kod. Neke stare metode servera blokirale su API: server je projektni QGS raščlanjivao na svoj način i zavisio od delova koje je trebalo ukloniti.

Izdvajanje serverskog koda nije bilo opcija, pa je morao biti prerađen. Učesnici su organizovali intenzivni razvojni sastanak u Lionu radi razmene vizije, planiranja i sledećih rezultata:

Prerada višeg nivoa

Svi servisi, WMS GetMap, WFS GetFeature, GetLegendGraphics, WCS, GetPrint i drugi, ponovo su napisani, neki poput WMS-a potpuno. Svaka čast programerima!

Nove mogućnosti
- Iscrtavanje u više niti kao na desktopu
- Nova opcija poverenja u metapodatke radi bržeg učitavanja projekta
- Podrška za WFS 1.1 <https://github.com/qgis/QGIS/pull/5297>
- Potpuno Python povezivanje serverskog API-ja
- Serverski servisi kao dodaci nalik dobavljačima

Dubinski, složeni i nezahvalni zadaci
- Uklanjanje svih singleton poziva
- Uklanjanje svih zavisnosti od starog parsera QGIS projektnih datoteka
- Smanjenje zavisnosti od GUI biblioteke. Pošto su fontovi potrebni za iscrtavanje karata, potpuno uklanjanje nije bilo izvodljivo.

Infrastrukturni zadaci
- Izrada platforme za proveru OGC usklađenosti i povezivanje sa kontinuiranom integracijom. Izveštaji se sada objavljuju na tests.qgis.org
- Dodavanje jediničnih testova\... i još jediničnih testova
- Provera QGIS servera na bezbednosne propuste, SQL ubacivanje i druge zlonamerne napade
- Početak profilisanja i poređenja performansi; za završetak je potrebno još pažnje i finansiranja

Prezentacija je održana na FOSS4G-EU u julu.

Razvoj ove mogućnosti finansirali su donatori QGIS.ORG-a
### Mogućnost: Segmentacija geometrije informacija o objektu na serveru
Mnogi veb klijenti ne prikazuju kružne lukove. Da bi ipak prikazali geometriju, na primer za isticanje objekta, nova opcija QGIS servera po projektu, u Projekat — Svojstva projekta — QGIS Server, segmentira geometriju pre slanja GetFeatureInfo odgovora klijentu.

![image117](images/entries/c6e36e36b5dc6fb0f5534ef11cb773781db4bf8c.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [Kanton of Zug](https://geo.zg.ch/)

Ovu mogućnost razvio je [Marco Hugentobler](https://www.sourcepole.ch/)
## Додаци
### Mogućnost: Uklanjanje statusa pouzdanog dodatka iz upravljača
<https://github.com/qgis/QGIS/pull/5272>
### Mogućnost: Uređivanje bez interneta sa kopiranjem samo izabranih objekata
Proširuje uređivanje bez interneta na rad sa podskupom velikih slojeva

Razvoj ove mogućnosti finansirao je DB Fahrwegdienste GmbH

Ovu mogućnost razvio je Matthias Kuhn
### Mogućnost: GDALTools prenet u Obradu
Dodatak GDALTools je uklonjen.

Sve njegove funkcije premeštene su u okvir Obrade, gde se koriste u skriptama, modelima i grupnim postupcima. Algoritmi su ažurirani novim GDAL parametrima, a interfejs unapređen dostupnošću naprednih parametara poput opcija izrade i NODATA vrednosti.

![image118](images/entries/ee1c51737225b6dac80a044f272319534fee2832.png.400x300_q85_crop.webp)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Instaliranje dodataka iz lokalnih ZIP paketa
Ručna instalacija dodataka sada je lakša, bez ručnog raspakivanja u direktorijum korisničkog profila.

![image119](images/entries/b0311613cf73564f4dc104772abfab551c391dad.jpg.400x300_q85_crop.webp)

Ovu mogućnost razvio je Alexander Bruy
### Mogućnost: Prilagođena pomoć dodataka u prozoru izraza
Dodaci koji pružaju izraze mogu dodati sopstvenu pomoć u HTML tekstu.

![image120](images/entries/ef610ef1efd507e9bf0ee905d8f8d24a40c753e5.png.400x300_q85_crop.webp)

Razvoj ove mogućnosti finansirao je [DFAT/DMI](http://dfat.gov.au)

Ovu mogućnost razvio je [Etienne Trimaille (Kartoza)](http://www.kartoza.com)
## Mogućnosti programiranja
### Mogućnost: Ažuriranje klasa geometrije
Klase geometrije temeljno su prerađene. Stare su preimenovane prema tabeli, a nove pravilno čuvaju Z i M atribute kada postoje.

Reference [https://github.com/qgis/qgis3.0\\\_api/issues/11](https://github.com/qgis/qgis3.0\_api/issues/11)

Time se konačno vraća dosledno imenovanje u API-ju geometrije
### Preimenovanja
| QGIS 2 | QGIS 3 |
| --- | --- |
| QgsPolygon | QgsPolygonXY |
| QgsMultiPoint | QgsMultiPointXY |
| QgsMultiPolyline | QgsMultiPolylineXY |
| QgsMultiPolygon | QgsMultiPolygonXY |
| QgsPolygonV2 | QgsPolygon |
| QgsMultiPointV2 | QgsMultiPoint |
| QgsMultiPolylineV2 | QgsMultiPolyline |
| QgsMultiPolygonV2 | QgsMultiPolygon |

Videti i <https://github.com/qgis/QGIS/pull/5491>

Ovu mogućnost razvili su Matthias, Nyall i drugi
### Mogućnost: Upravljač zadacima
Uvodi okvir za izradu pozadinskih zadataka sa centralizovanim upravljačem

Nove klase: QgsTask, interfejs dugotrajnih pozadinskih zadataka, i QgsTaskManager, upravljač grupama, dostupan i kao član QgsApplication za praćenje zadataka cele aplikacije

Jednostavna Python metoda QgsTask.fromFunction izrađuje zadatak iz funkcije bez izvedene QgsTask klase

Podrška za zavisne zadatke

Otkazivanje zadatka od koga drugi zavise otkazuje i sve zavisne zadatke.

Upravljač obrađuje zavisne slojeve

Ako se uklanjaju slojevi od kojih zadatak zavisi, automatski se otkazuje

QgsTask zadaci mogu imati podzadatke

QgsTask::addSubTask dodaje QgsTask podzadatke, koji mogu imati svoje zavisne zadatke.

Podzadaci nisu vidljivi korisniku, koji vidi samo ukupni napredak i stanje nadređenog zadatka.

Time se zadaci grade od manjih komponenti. Upravljač pokreće i raspoređuje podzadatke, pa mogu raditi paralelno kada zavisnosti to dozvoljavaju.

Podzadaci mogu imati sopstvene podzadatke.

Promena omogućava neposredno preslikavanje algoritama obrade i modelara na arhitekturu upravljača zadacima.

Razvoj ove mogućnosti finansirao je QGIS Grant Program

Ovu mogućnost razvio je [Nyall Dawson (North Road)](https://north-road.com/)
### Mogućnost: API za prevlačenje prilagođenih stavki pregledača
Realizacije QgsDataItem mogu pružiti hasDragEnabled(), mimeUri() i QgsCustomDropHandler za obradu prevlačenja prilagođenih stavki.

Ovu mogućnost razvio je Martin Dobias

{{<content-end >}}
